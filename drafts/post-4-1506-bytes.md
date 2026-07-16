# 1,506 bytes to say OK

<!--
SERIES: MCP_Assist v3 — post 4 of 4
ONE CLAIM: An ack is a measurement instrument; when the one bit that matters
is scattered across dozens of fields, agents will misread failure as success
— so design the envelope so the load-bearing signal cannot be missed.
DRAWS ON: the measured envelope baseline (decision-input/d2); phantom acks +
MCP isError contract (validation/spec-notes); v3 work items 3 (loud dedup)
and 8 (compact layered status); the honest-eval posture incl. the
pre-registered null.
TARGET: ~1,500 words. STATUS: draft for operator review.
DIAGRAM: "Anatomy of an ack" — see design/brief-post-4.md.
-->

On July 15th we serialized one acknowledgment from our memory server and
counted. Writing a 320-byte value produced a 1,506-byte ack: 34 top-level
fields, roughly 1.19 KB of envelope per write, landing in the writer's
context window every single time. That overhead ratio — envelope
outweighing payload nearly five to one — is not the finding. The finding is
what a reader has to do with those 34 fields.

Buried among them are the signals that decide whether the write actually
happened the way you intended: `verified_persisted`, `deduplicated`,
`quarantined`, `screening`, `content_hash`, `revision_id`, the read-back
latency. Seven or more fields that a careful consumer must locate,
interpret, and *combine* before it knows whether to trust its own write.
There is no single field that says the one thing every writer needs to
know: did this do what I meant, yes or no, and if not, why.

## Trust-signal diffusion

The discourse around verbose tool responses has settled on one critique:
token cost. Fair, measurable, crowded — the flagship numbers in that
conversation are 70–77% output-token reductions from batching tool calls in
code. But cost is the lesser problem with a 34-field ack. The greater one
is that scattering trust signals is functionally equivalent to hiding them.

An agent reading an ack is doing signal detection under noise, and the
noise is the envelope itself. Thirty-three fields that almost never matter
train every reader — human and model alike — that ack fields don't matter.
Then the thirty-fourth arrives carrying `deduplicated: true` inside a
success-shaped envelope, and the read is: success. We watched precisely
this in the two-project bug from post 2: the field that would have revealed
a swallowed write was *present in the ack*, technically legible, and
functionally invisible. The instrument recorded the anomaly; the instrument
was unreadable.

Call the failure mode a phantom ack: a response whose overall shape says
"success" while its details, correctly assembled, say something else. A
deduplicated write that stored nothing new. A rejected value quarantined at
write time. In each case the honest answer to "did this do what I meant?"
is *no, or not exactly* — and the envelope's answer, read the way envelopes
actually get read, is yes.

## Where the failure signal should live

MCP has an opinion about this, and it is more interesting than it first
looks. The 2025-06-18 schema says: "Any errors that originate from the
tool SHOULD be reported inside the result object, with `isError` set to
true, not as an MCP protocol-level error response. Otherwise, the LLM would
not be able to see that an error occurred and self-correct."

Read carefully, that SHOULD binds the *server's reporting channel*: put
tool-level failures in-band, where the model can see them. It says nothing
about client handling — so a measurement client that raises on `isError`,
turning every in-band tool error into a hard stop, is imposing a
client-side contract of its own. That is not a spec violation; the spec is
simply silent there. We note this precisely because we run such a client in
our own evaluation harness, and for a while we suspected the combination
was somehow illegal. It isn't. The server's duty is to make failure
*visible in-band*; the client's freedom is to decide how loudly to react.
The tension is real but it lives in contract design, not in compliance.

That reading drove the v3 error surface. Recoverable, tool-originated
failures — an idempotency conflict, a validation rejection — return in-band
with `isError`, visibly, where the model can self-correct. Protocol-level
errors stay reserved for unknown tools, invalid arguments, server failure.
And the statuses that used to hide inside success envelopes got promoted:
a deduplicated write now escalates to a top-level non-success indicator
rather than riding along as field 19 of 34.

## Compressing the envelope

The v3 answer to diffusion is a compact layered status: a single composite
summary field as the default ack surface — one place a reader looks, one
value that is only clean when every layer beneath it is clean — with the
full diagnostic block available behind a `verbose: true` flag for the
consumers that genuinely want all 34 fields. Any non-success in any layer
escalates into the composite; nothing rides silently inside a
success-shaped envelope.

The design rule underneath: **an ack is a measurement instrument.** Its
job is not to dump state; its job is to make one determination — did the
write do what the writer meant — and to make that determination impossible
to misread. The 1,506-byte baseline is the number to beat, and it will be
beaten not by deleting fields for thrift but by ranking them: one composite
answer by default, everything else on request. (Old acks are unchanged
under the default variant profile; the schema change is additive. Merged in
PR #12; per the discipline running through this series — merged, 330 tests
green, not yet deployed, and this post claims nothing about production
until the deploy probes pass.)

## The eval posture that found all of this

This series exists because we measure our own systems and publish the
readings, so post 4 closes with the reading that did not go our way.

Early results from a skill-transfer experiment showed a headline too good
to trust: 100% task compliance with a written conventions document versus
64.8% without. We flagged the number's fragility ourselves — small n,
one task family, a measurement client whose raise-on-isError contract
could inflate the gap — and pre-registered a replication before promoting
it anywhere. The replication returned null. No detectable effect.

Both numbers ship in the same sentence, because that is the point of
pre-registering. A null result is not the absence of a finding; it is a
finding about the limits of the first finding, and it is the only thing
that separates measurement from marketing. The strongest instruction-
following numbers we are willing to build on are therefore not our own —
they are AgentIF's (arXiv:2505.16944): best-model Constraint Success Rate
59.8%, Instruction Success Rate 27.2%, tool-constraint scores below 30%
for most models measured. Those figures carry the same argument our null
protected us from overclaiming: model discipline is a prior, not an
enforcement mechanism, which is why every fix in this series pushed
enforcement into the server.

One more disclosure in the same spirit: the write-screening and delimiter
mechanics this store uses — quarantining instruction-shaped values,
wrapping stored strings in untrusted-data markers — are *hygiene*. They
raise the floor against accidents. They are not an adaptive-adversary
defense, and our own review classifies the trust boundary as behind the
current literature, to be fixed before scaling. A series about honest
instrumentation does not get to end on an inflated security posture.

## The general lesson

Count your own envelope. Serialize one ack from whatever store or tool
your agents write to, and count three things: total bytes, total fields,
and — the one that matters — how many fields a reader must combine to
answer "did this do what I meant?" If the answer is more than one, you do
not have a status; you have a puzzle, and you are betting your data
integrity on every future reader solving it under context pressure, every
time.

We measured ours: 1,506 bytes, 34 fields, at least 7 pieces of the answer.
The write it described was 320 bytes long. The most expensive thing in
that envelope was not the bandwidth. It was the attention of every reader
who had to reassemble "OK" from seven fragments — and the one reader, one
day, who reassembled it wrong.

<!--
SOURCE TAGS (for operator fact-check, not for publication):
- 1,506 bytes / 34 fields / 320-byte value / ~1.19KB / ≥7 trust fields, measured 2026-07-15 (V2 control write probe/sha-full, dev/v3-probe-20260714): decision-input/d2 rev 1 + operator brief inherited facts.
- MCP isError exact quote + server-channel vs client-contract reading (schema 2025-06-18): validation/spec-notes rev 1. Quote is a spec text excerpt used as the single quotation of this post.
- v3 items 3 & 8 (loud dedup escalation; compact layered status, composite default + verbose:true; additive schema, old acks unchanged): CLAUDE_CODE_PROMPT work items 3, 8 + constraints section.
- 100% vs 64.8% + pre-registered skill-transfer-v1 null: operator brief hard citation rules — used ONLY with caveats and the null beside it, per rule. Experiment-level detail beyond this: [OPERATOR: confirm phrasing matches the report's account].
- AgentIF (arXiv:2505.16944) CSR 59.8% / ISR 27.2% / tool sub-30%: validation/literature-ledger rev 1. The unsourced ~43.7% figure is NOT cited.
- Hygiene-not-security + "behind the literature, fix before scaling": operator brief hard citation rules (report classification).
- 70-77% output-token reduction (token-cost discourse): MCP Discussion #1780 via research/discourse-map.md.
- Merged-not-deployed: build/v3-phase0-1-complete rev 2 + baton/replit-deploy rev 2.
-->
