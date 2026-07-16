# Design brief — Post 2: "Two projects, one bug"

Dominant hue: indigo (writers). Both assets follow design/visual-system.md.

## Hero (1200×630)

**Single idea: two distinct writes entering one dedup scope; one comes
out.**

Right card: two writer badges left (filled indigo `writer A`, outlined
indigo `writer B`), each emitting a payload rect (mono: `payload A`,
`payload B` — visibly different heights). Both arrows converge into a
single slot in the boundary wall labeled in mono
`event_id: 9f2c… · scope: (namespace, actor)`. Right of the wall: ONE
stored revision (payload A's) and TWO returning ack arrows — both
labeled `200 OK`; B's ack is drawn in amber with a hairline crack motif
(the phantom). Payload B's rect ghosts to 20% opacity at the wall.
Left panel: kicker `… · 02`; title with "one bug" in indigo. Hero
number: `×2` with sub-label `same bug, independent projects`.

## Inline diagram: "One key, two writers" (≤1400px wide)

**Single idea: the v3 three-outcome dedup decision table, drawn as
paths through the boundary.**

Three horizontal lanes crossing the teal boundary wall, all starting
from the same `event_id`:
Lane 1 `same fingerprint` → passes through → mono ack
`deduplicated: true` escalated chip (amber, top-level) → "true retry,
original result returned".
Lane 2 `different fingerprint` → bounces at the wall → amber mono error
`idempotency_conflict` → "the 422 case — the swallowed write becomes a
loud failure".
Lane 3 `original still processing` → held at the wall (dashed pause
mark) → mono `idempotency_in_flight` → "the 409 analog — wait, don't
retry".
Beneath the wall, a small mono footnote block: `fingerprint = sha256(
tool + namespace + key + kind + JCS(payload) + meta)` and "computed at
the boundary, never post-jsonb".
Caption (drafted): "v3 makes the payload part of write identity. A
replayed event_id with a matching RFC 8785 fingerprint dedups loudly; a
mismatched fingerprint is rejected as idempotency_conflict instead of
returning the first writer's ack; a concurrent replay waits. Merged in
PR #12, not yet deployed."
Alt text: "Three-lane diagram of dedup outcomes at the write boundary:
loud dedup, idempotency_conflict rejection, and in-flight hold."
