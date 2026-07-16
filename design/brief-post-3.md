# Design brief — Post 3: "Server bugs wearing skill costumes"

Dominant hue: teal (the boundary/platform). Both assets follow
design/visual-system.md.

## Hero (1200×630)

**Single idea: a prose rule draped over server machinery — the costume.**

Right card: a server block (teal machinery rect, mono label
`write boundary`) wearing a literal draped outline (dashed ink line,
tailor's-pattern style) shaped like a speech ribbon carrying the mono
sentence `"always write full 40-char shas"`. A tag hangs off the drape:
`skill rule · enforcement: hope`. Below, an arrow labeled "v3
migration" points to the same server block undraped, with the rule now
inside the wall as a validator chip: mono `sha_equiv ✓ reject non-hex ·
resolve prefix → 40`. The retired ribbon lies folded at the corner at
30% opacity.
Left panel: kicker `… · 03`; title with "costumes" in teal. Hero
number: `27.2%` with sub-label `best-model instruction success ·
AgentIF (arXiv:2505.16944)`.

## Inline diagram: "One value, two readers" (≤1400px wide)

**Single idea: the same 7-char sha judged differently by two consumers —
the live 2×2 probe, drawn.**

Center: a claim rect with mono `repo_sha: 398b38a` (truncation visibly
short next to a faded full-length ghost `398b38ae…3b3e8b2`). Two arrows
out: to `coord_reconcile` (mono sublabel `sha_match · prefix-aware,
min 7`) returning a green `current` chip; to `coord_health` (mono
sublabel `!= · string-strict`) returning an amber `stale` chip. A
bracket spans both results labeled "one fact, two verdicts". Below, a
2×2 mini-table in mono: rows `7-char / 40-char`, columns `reconcile /
health`, cells `current·stale / current·current`. A thin footer arrow:
"v3: both consumers adopt one sha_equiv module; the write boundary
canonicalizes — probe becomes a regression fixture".
Caption (drafted): "A curator wrote a truthful 7-character sha. The
reconciler's prefix-aware match called the claim current while the
health scan's strict string comparison called it stale — verified by a
live 2×2 probe. The fix unifies both consumers behind one equivalence
module and canonicalizes at the write boundary. Merged, not deployed;
file:line attributions cited at pre-fix head 0d0fe9b2."
Alt text: "Diagram of one truncated commit sha evaluated by two
consumers with conflicting verdicts, and the v3 unification beneath."
