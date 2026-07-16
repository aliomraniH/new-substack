# A verdict is a snapshot, not a subscription

<!--
SERIES: MCP_Assist v3 — post 1 of 4
ONE CLAIM: A verification verdict is only true at the moment it was computed;
any system that serves verdicts without their age will eventually serve a
confident lie.
DRAWS ON: findings 1.x (verdict decay, three namespaces); v3 work item 2
(verdict freshness) and item 5 (temporal_mode); the 07-14 stale-snapshot
incident recorded in validation/world-refresh.
TARGET: ~1,400 words. STATUS: draft for operator review.
DIAGRAM: "The half-life of a verdict" — see design/brief-post-1.md.
-->

On July 14th, a context pack assembled for a build session reported that a
known data defect was still live in our memory store. It cited a
verification verdict as evidence. The verdict was real, correctly computed,
and stored append-only, exactly as designed. It was also describing a world
that had stopped existing the day before: the defective entry had been
repaired on July 13th, thirty-five seconds after a curator wrote it. The
context pack read the old verdict and passed the dead fact forward as
checked truth.

Nothing malfunctioned. That is the uncomfortable part. Every component did
what it was built to do, and the system as a whole told us something false.

## The mechanism

Our coordination store lets agents write claims — assertions about external
mutable state, like "this branch is green" or "PR #7 is merged" — with
provenance attached: a repo, a branch or PR number, a commit sha. A
reconciler then checks each claim against live GitHub and records a verdict:
`current`, `stale`, or `unverifiable`. Verdicts are stored append-only under
their own keys. The user's claim is never rewritten; the evidence
accumulates beside it.

This design is right, and it contains a trap. A verdict is the output of a
comparison between a stored claim and the world *at one instant*. The claim
half of that comparison is frozen in the store. The world half keeps moving.
The verdict, sitting in the store with the durability of a fact, is actually
the most perishable object in the whole system — and it looked exactly as
fresh on July 14th as the moment it was written.

We measured how bad this gets in practice. Across three independent
namespaces in the same store, we found verdicts being read and relied on
long after any reasonable freshness window. The worst case was a verdict
279.7 hours old, in a namespace whose declared staleness window was 72
hours — nearly four times past expiry, still being served without comment.
On July 15th we observed another namespace's verdicts at 289.2 hours against
the same 72-hour window. Three namespaces, one failure shape. This is not an
edge case; it is the default behavior of any append-only verdict store that
does not surface age at read time.

## Why nobody catches it

The subtlety is that a stale verdict does not look wrong. A missing verdict
prompts a re-check. A verdict that says `stale` prompts a refresh. But a
verdict that says `current` — computed eleven days ago — reads as
reassurance. It arrives with all the trappings of verification: a
timestamp a reader could inspect but doesn't, a state field in confident
lowercase, the institutional weight of having been checked by machinery
rather than asserted by a model.

The July 14th incident is worth being precise about, because we were the
real consumer in the wild that the failure mode found. The defective entry —
a curator had written a truncated commit sha; post 3 in this series is that
story — was superseded on July 13th at 18:31:45Z. The reconciler's snapshot
of the *old* revision remained the latest verdict on record. The context
pack did what any reasonable reader does: it took the latest verdict at face
value. Verification machinery, read naively, laundered a stale fact into a
trusted one.

The neighboring work in this space stops one step short of the problem.
Systems that witness claims against live git state — checking a "safe to
delete" assertion by running `git ls-remote` and matching shas — produce
excellent receipts and treat them as a census: verified once, filed forever.
Temporal knowledge graphs invalidate facts when *new contradicting
information arrives in the graph*; nothing re-opens a fact because an
external referent moved and no new information arrived. In both framings,
verification is an event. What the July 14th incident taught us is that
verification is a *decaying assertion about an instant* — a snapshot,
not a subscription. Nobody re-runs the camera for you.

## The fix that shipped

The v3 change is small, which is the point. Every verdict read now returns
`checked_at` and a computed `age_hours` beside the state. A verdict older
than its namespace's `claim_staleness_hours` window carries
`freshness: "expired"` inline — in the read path itself, not in a separate
health report a diligent reader might consult. The reader that trusted the
July 14th snapshot would instead have seen a verdict marked expired and
been forced to re-reconcile before relying on it. The health scan gained a
`needs_reverification` list built on the same arithmetic, so a session can
see at bootstrap which of its trusted facts are running on old film.

A second change guards the other end of the problem. Some stored facts are
*meant* to describe an instant: "the run completed at commit X" should not
go stale because the branch later moved to commit Y. v3 adds a
`temporal_mode` on entries — `head_tracking` claims decay when the head
moves; `historical_snapshot` entries verify that the sha exists and the
evidence holds, and never compare against head at all. A verdict store that
cannot tell these apart will either nag you about history or quietly rot
your present. Ours did the latter; now it distinguishes.

Two honesty notes, because this series runs on the same discipline it
describes. First: these changes are merged — PR #12 into main on July 15th,
330 tests passing — but merged is not deployed. The production server will
serve age-annotated verdicts only after the deployment and its post-deploy
probes pass, and until then nothing in this post claims otherwise. Second:
the freshness window itself is a policy number. 72 hours was our choice;
nothing in the math tells you the right window for your store. What the
math does tell you is that *whatever* window you declare, an append-only
verdict store will sail past it silently unless age is computed at read
time, every read.

## The general lesson

Any system that caches the result of an expensive check — a CI status
badge, a dependency audit, a security scan, an LLM judge's approval —
contains this failure in embryo. The check is a function of the world; the
cache is a value. The gap between them grows monotonically with wall-clock
time, and the cached value carries no visible indication that it is
widening. We had built machinery specifically to catch stale *claims*, and
the machinery's own outputs became the stale claims. The instrument
measuring the decay was itself decaying, one layer up, where we had not
thought to point it.

The repair is not sophistication. It is one timestamp, one subtraction, and
the discipline of performing the subtraction at read time rather than
trusting write-time state. A verdict that arrives as "current, checked 4
hours ago" and a verdict that arrives as "current, checked 280 hours ago,
expired" cost the same to serve. Only one of them can mislead you.

The verdict was correct on July 3rd. Nobody asked it again until July 15th.
The store now makes sure that when nobody asks, the verdict says so itself.

<!--
SOURCE TAGS (for operator fact-check, not for publication):
- 07-14 stale-snapshot incident + 07-13T18:31:45Z repair: validation/world-refresh rev 2, dev/mcp-assist-memory; also inherited-facts brief.
- 279.7h worst case / three namespaces / 72h window: operator brief inherited facts (Phase-A settled). Report-level detail (which three namespaces) intentionally not named: [OPERATOR: confirm if you want them named].
- 289.2h skill-transfer observation on 2026-07-15: CLAUDE_CODE_PROMPT_v3-phase0-1.md work item 2 (artifact 2958e91f...).
- v3 items 2 & 5 (freshness, temporal_mode) + "merged, PR #12, 330 tests, NOT deployed": build/v3-phase0-1-complete rev 2 + baton/replit-deploy rev 2 (merge commit 60cf432d203d948bea42fb3649592656859e51d4).
- Neighbor characterizations (receipts-as-census; graph invalidation internal-only): research/discourse-map.md items (fabswill; getzep/graphiti README).
-->
