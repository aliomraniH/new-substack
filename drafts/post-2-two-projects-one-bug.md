# Two projects, one bug

<!--
SERIES: MCP_Assist v3 — post 2 of 4
ONE CLAIM: Idempotency machinery that returns success for a write it did not
perform is a data-loss mechanism wearing a safety feature's uniform — and the
strongest evidence we have for that is the same bug surfacing independently
in two projects.
DRAWS ON: findings on the event_id trap (replicated across two projects);
v3 work items 3 (loud dedup) and 4 (RFC 8785 idempotency fingerprint);
validation/spec-notes (IETF idempotency draft, JCS pitfalls).
TARGET: ~1,500 words. STATUS: draft for operator review.
DIAGRAM: "One key, two writers" — see design/brief-post-2.md.
-->

The write returned success. Revision id, content hash, verified-persisted
flag — everything a careful client checks. The value it claimed to have
stored was not the value in the store.

That is the whole bug. It took two projects to understand it, because in
the first project it looked like a convention question and in the second it
looked like data loss.

## The safety feature

Our memory server supports exactly-once writes. A client passes a stable
`event_id` with each write; if the same `event_id` arrives again — a retry
after a timeout, a replayed job, a crashed session resuming — the server
recognizes it and returns the original result instead of writing a
duplicate revision. This is standard, correct, and genuinely necessary:
agents retry far more than humans do, and an at-least-once world without
dedup produces duplicate side effects. The tutorials in this space cover
that direction thoroughly — hash the call into a key, dedup server-side,
done.

The failure nobody writes about runs the other way. Dedup has a *scope*:
some tuple of attributes that defines "the same write." Ours was scoped to
namespace and actor. Two writes in the same namespace, from the same actor
string, carrying the same `event_id`, are the same write — by definition,
regardless of what payload they carry.

Read that again with an adversarial eye. The payload is not in the scope.

## Project one: discovered by convention

The first sighting was not an incident but a design smell. In a measurement
setup, a subject-under-test and the instrument recording it were both
writing to the same namespace, and someone proposed they share an actor
string for tidiness. Walking the dedup logic showed why they must not: if
the subject and the instrument ever collided on an `event_id`, the second
write — a *legitimately distinct* record — would be silently absorbed into
the first. The instrument would receive a success ack describing the
subject's write. The measurement record would simply not exist, and every
signal available to the instrument would say it did.

We wrote it down as a convention: *a subject under measurement and the
instrument recording it must never share an actor.* A sentence in a
document. It worked, in the way conventions work — for everyone who read
the sentence, remembered it, and was not an LLM sampling under pressure.

## Project two: discovered by data loss

The second sighting was the incident the convention had predicted. A
different project, same server: two writers sharing an actor identity
collided on an event id, and a test-scenario write vanished — swallowed by
dedup, acked as success. The record we expected to analyze was not there.
The ack that should have warned us was indistinguishable from every honest
ack around it: `deduplicated: true` was present, but as one field among
dozens in a success-shaped envelope, and nothing escalated it. (How an ack
buries its one important bit under thirty-three unimportant ones is post 4
of this series.)

One project produced a rule; the other produced a missing row. The same
scope decision, found twice, independently, by teams looking at different
symptoms. Replication is the strongest confirmation our store has for any
finding, and it is what separates "we think this API is sharp-edged" from
"this API cuts people." A bug report is an anecdote. The same bug in two
codebases is a property of the design.

## What the standards actually say

It turns out the HTTP world has already litigated this. The IETF's
Idempotency-Key draft (draft-ietf-httpapi-idempotency-key-header, revision
-07 — an Internet-Draft, not an RFC) is precise about the case we hit:
reusing an idempotency key with a *different payload* is a MUST NOT, and
the server SHOULD reject it with 422 Unprocessable Content rather than
serve the cached response. A 409 is reserved for the concurrent case — a
retry arriving while the original request is still in flight. And the draft
explicitly permits an "idempotency fingerprint" alongside the key: a digest
of the payload that lets the server tell a true retry from a key collision.

Measured against the draft, our behavior was the worst available option:
same key, different payload, cached response, status 200. Not a rejection,
not a conflict — a phantom ack.

## The fix that shipped

The v3 change makes the payload part of the identity. Every write now
computes an idempotency fingerprint: a SHA-256 over the tool name,
namespace, key, kind, and the payload canonicalized under RFC 8785 (JSON
Canonicalization Scheme), plus the meta envelope. The dedup decision then
has three outcomes instead of one:

Same event_id, same fingerprint: a true retry. Dedup, return the original
result. This is the case the machinery was always right about.

Same event_id, different fingerprint: a collision. The write is rejected
with a distinct `idempotency_conflict` error — the draft's 422 case,
surfaced in-band where the model can see it and correct. Project two's
vanished record becomes a loud, immediate, actionable failure at the moment
of the second write.

Same event_id, original still processing: a distinct `idempotency_in_flight`
signal — the 409 analog, kept separate because a conflict you should not
retry and a race you should wait out demand different responses.

Canonicalization is where this fix would have quietly broken if the
implementation had been casual, so the sharp edges are worth recording.
RFC 8785 serializes numbers per ECMA-262 shortest-round-trip rules, which
Python's `json.dumps` does not honor — we use a compliant library rather
than hand-rolling. NaN and Infinity hard-error as validation failures
rather than being skipped. And the fingerprint is computed at the API
boundary, over the incoming payload, never after a Postgres jsonb
round-trip — jsonb re-canonicalizes numbers and key order, so a read-back
fingerprint will not match the write-time fingerprint, and a dedup layer
built on the wrong side of the database would refuse every honest retry.

Alongside the fingerprint, an interim guard shipped for the swallow case:
`deduplicated: true` now escalates to a top-level non-success indicator
rather than riding along inside a success envelope. A deduplicated write
may be exactly what you wanted — but you get to decide that, rather than
having the decision made invisibly on your behalf.

The usual status note: these changes are merged — PR #12, 330 tests green —
and not yet deployed to production. The two-project bug is fixed in the
branch and on main; it is not fixed in the world until the deploy probes
pass, and we will not say otherwise.

## The general lesson

Every idempotency mechanism is a definition of identity: *these two
requests are the same request.* That definition is a policy decision
wearing an implementation detail's clothes. Scope it too narrowly and
retries duplicate; scope it too broadly and distinct writes merge. The
second failure is strictly worse, because it destroys data while reporting
success — and because the tutorials, the libraries, and your own intuition
are all busy defending against the first.

If you operate a store that multiple agents write to, the audit takes an
afternoon: enumerate the dedup scope, ask what happens when two writers
collide inside it with different payloads, and check whether the answer is
a rejection, a warning, or a cached success ack. Then ask the harder
question — whether anything in your ack would tell the losing writer that
it lost.

Ours didn't. Twice.

<!--
SOURCE TAGS (for operator fact-check, not for publication):
- event_id dedup scoped to (namespace, actor): memory_save tool contract (live server docs) + operator brief inherited facts.
- Two-project replication (convention in one, data loss in the other): operator brief inherited facts (Phase-A settled). Project-level specifics (T02 collision shape in skill-transfer) inherited via CLAUDE_CODE_PROMPT work item 3; deeper incident detail lives in the findings report: [OPERATOR: confirm the project names should stay unnamed].
- IETF draft rev -07 semantics (422 payload mismatch, 409 concurrent-only, fingerprint permitted; "Internet-Draft, NOT an RFC"): validation/spec-notes rev 1.
- RFC 8785 pitfalls (ECMA-262 numbers, Python non-compliance, NaN hard-error, boundary-not-jsonb): validation/spec-notes rev 1.
- v3 items 3-4 (loud dedup; fingerprint; idempotency_conflict vs idempotency_in_flight): CLAUDE_CODE_PROMPT work items 3-4; merged status per build/v3-phase0-1-complete rev 2 (PR #12, merge 60cf432d..., 330 tests).
- "Tutorials cover the duplicate direction": research/discourse-map.md (Chanl, TianPan, crewAI #5802).
-->
