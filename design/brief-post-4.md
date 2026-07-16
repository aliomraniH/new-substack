# Design brief — Post 4: "1,506 bytes to say OK"

Dominant hue: green (verified/current — used sparingly, earned). Both
assets follow design/visual-system.md.

## Hero (1200×630)

**Single idea: the ack drawn to scale — envelope dwarfing value, trust
signals scattered.**

Right card: two horizontal byte-bars drawn to true scale on one axis:
top bar `value · 320 B` (teal, short); bottom bar `ack · 1,506 B`
(paneled into 34 thin segments with 2px gaps). Seven segments
highlighted amber and connected by thin leader lines to mono labels
fanned right (`verified_persisted`, `deduplicated`, `quarantined`,
`screening`, `content_hash`, `revision_id`, `readback_latency_ms`).
The remaining 27 segments in line-gray. A small bracket over the seven:
"the answer, in fragments".
Left panel: kicker `… · 04`; title with "OK" in green set inside a tiny
composite-status chip. Hero number: `34` with sub-label `fields to say
one thing · measured 2026-07-15`.

## Inline diagram: "Anatomy of an ack" (≤1400px wide)

**Single idea: same write, two envelope designs — 7-fragment puzzle vs
one composite answer that only turns green when every layer beneath is
clean.**

Left half (TODAY): the 34-field ack as a stacked ledger card, the 7
trust fields amber-highlighted at their true scattered positions
(fields 3, 8, 11, 19, 22, 26, 31 — positions illustrative), with a
reader's eye-path drawn as a jagged polyline touching all seven,
labeled "7 lookups to answer one question".
Right half (v3, opt-in): a compact card: one composite chip at top —
mono `status: clean` in green, with the layer list beneath it as small
gray ticks (persisted · not deduplicated · not quarantined · verified);
a second state of the same card beside it showing escalation: composite
chip amber `status: deduplicated` with the triggering layer bolded.
Footnote in mono: `full block behind verbose:true · additive schema —
default acks unchanged`.
Caption (drafted): "One write, two acks. Today's envelope spends 1,506
bytes and 34 fields on a 320-byte value and scatters the trust decision
across at least seven of them; the v3 composite collapses the decision
into one field that is only clean when every layer is, with the full
block on request. Measured 2026-07-15; merged, not yet deployed."
Alt text: "Comparison of a 34-field acknowledgment with seven scattered
trust fields versus a single composite status chip with escalation."
