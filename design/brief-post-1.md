# Design brief — Post 1: "A verdict is a snapshot, not a subscription"

Dominant hue: amber (decay). Both assets follow design/visual-system.md.

## Hero (1200×630)

**Single idea: a verification verdict visibly aging while the world it
described moves on.**

Right card: a horizontal time axis (mono ticks: `Jul 3`, `Jul 13`,
`Jul 14`, `Jul 15`). At Jul 3 a verdict chip (green ring, mono label
`current · checked_at 07-03`) attaches to a claim rectangle. Rightward,
the chip's ring fades green→amber (the teal→amber decay fade applied to
the ring only); at Jul 14 an indigo reader badge connects to the chip
with the label "read as fresh". Above the axis at Jul 13, the
world-card (dark ink, mono `sha 398b38ae… superseded`) slides one tick —
the world moved; the chip did not. Shaded gray band from Jul 3 spanning
72h, edge-labeled `claim_staleness_hours: 72`.
Left panel: kicker `COORDINATION MEMORY / FIELD NOTES · 01`; title with
"snapshot" in amber. Hero number (Space Grotesk): `279.7h` with mono
sub-label `oldest verdict served · window 72h`.

## Inline diagram: "The half-life of a verdict" (≤1400px wide)

**Single idea: same store, before/after v3 — the identical stale verdict
read naively vs read with age inline.**

Two stacked panels sharing one time axis.
Top (BEFORE): claim rect + verdict chip `current` at t₀; reader at
t₀+279.7h receives mono ack `{state: "current"}`; a small amber flag
notes "no age surfaced". Bottom (AFTER): identical geometry; reader
receives `{state: "current", checked_at: …, age_hours: 279.7,
freshness: "expired"}` with `freshness: "expired"` set in amber mono;
an arrow loops back to the world-card labeled "forces re-reconcile".
Labels are short sentences; the 72h band shaded in both panels.
Caption (drafted): "The same verdict, read 279.7 hours after it was
computed, against a 72-hour freshness window. Before v3 the read
returns confident state with no age; after, age is computed at read
time and expiry arrives inline. Measured 2026-07-15; the change is
merged, not yet deployed."
Alt text: "Two-panel timeline comparing a stale verdict read without
age information versus with age_hours and an expired flag inline."
