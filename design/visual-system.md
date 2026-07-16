# Visual system — MCP_Assist v3 series

One system for all four posts: recognizable as a set at thumbnail size,
legible as instruments up close. Everything here is original; the style
references in research/discourse-map.md §2 informed contrasts (what the
space's visuals never draw: two writers colliding, a verdict aging, an
envelope anatomized), not forms to copy.

## Design stance

The posts are readings from instruments. The visuals are therefore drawn
as **instrument panels, not illustrations**: timelines, ledgers, scale
drawings, schematics. No mascots, no isometric clip-art, no gradient
hero-blobs. Every figure makes one measurement visible, carries its
numbers on the figure, and has a 2–4 sentence caption that could stand
alone (the caption-does-the-teaching pattern).

## Palette

Base neutrals (series chrome, from the operator's existing token set):

- bg `#E5E9EE` · panel `#F7F9FB` · card `#FFFFFF`
- ink `#152437` · muted `#5C6D7F` · line `#C6D1DB`

Categorical (semantic, fixed assignment — color follows the entity,
never rank). Validated with the dataviz six-checks validator,
2026-07-15: light mode ALL PASS; dark mode PASS with a contrast WARN on
indigo (2.66:1 vs dark surface) — relieved because every mark in this
grammar is direct-labeled, and dark mode substitutes the lighter indigo
step below.

- **teal `#079BA8` — the store / the boundary.** Memory entries, the
  write boundary wall, server machinery.
- **amber `#B06F1F` — decay / warning.** Staleness, expired freshness,
  the aging side of any timeline.
- **indigo `#5A4FB3` — writers / agents.** Actors, curators, sessions.
  Dark-mode step: `#6B60C4`. Second concurrent writer: outlined
  (stroke-only) indigo, never a new hue.
- **green `#1E8B54` — verified / current.** Passing verdicts, confirmed
  remote state, clean gates.

Status is carried by green/amber plus neutral gray `#5C6D7F` for
`unverifiable` — status colors are never reused as "series 4," and a
status is never color-alone (always chip + word).

Sequential (ages, byte scales): one hue, teal light→dark
(`#D7EEF1 → #079BA8 → #0A5F66`). Diverging is not used in this series —
none of our stories have a true two-pole axis; polarity is always
current-vs-stale, which is status, not diverging.

## Typography

- Display / titles: **Space Grotesk** (600). Set tight; sentence case.
- Body / captions: **Inter** (400/500).
- Data, keys, shas, field names, verdict chips: **IBM Plex Mono**
  (400/600). Anything that could appear in a terminal appears in mono —
  this is the series' most recognizable tic. Shas always render in mono
  with the truncation visible: `398b38a` vs
  `398b38ae…3b3e8b2` (never fake-full).

## Diagram grammar (how the recurring objects are always drawn)

- **Memory entry / claim**: a mono-labeled rounded rectangle (2px teal
  stroke, white fill), key on the first line, kind chip top-right.
  Revisions stack behind it with 2px surface gaps (append-only made
  visible).
- **Verdict**: a small circular chip attached to an entry's lower-right:
  green ring = current, amber ring = stale, gray dashed ring =
  unverifiable. Every verdict chip carries `checked_at` age text beside
  it in mono — a verdict is never drawn without its age (the system
  enforces post 1's thesis).
- **Writer / agent**: an indigo square badge with a mono actor label.
  Two writers = filled vs outlined indigo, never two hues.
- **The boundary**: a vertical teal double-line. Validation events are
  drawn AT the wall: accepted values pass through a gap; rejected values
  bounce with a mono error label (`idempotency_conflict`). The wall is
  the series' signature motif — it appears in every post's inline
  diagram and the header system.
- **Time**: always left→right, with wall-clock ticks in mono; decay is
  a teal→amber fade along the axis, and windows (e.g. 72h) are shaded
  panel-gray bands with a labeled edge.
- **The world / GitHub**: a dark-ink card at the far right, mono sha
  labels; head-moves are drawn as the card sliding to a new tick.
- **Flows**: 2px lines, arrowheads only where direction is the point;
  labels are full short sentences in Inter, not single nouns
  (adopted from the caption-teaches pattern).
- **Numbers on figures**: every figure carries its real measured numbers
  (279.7h, 1,506 B, 34 fields) in mono, with measurement date in the
  caption. One hero number per figure maximum, set in Space Grotesk.
- Hover/interaction specs apply only if a figure ships as embedded HTML;
  Substack targets are static exports (PNG/SVG), so tooltips are
  replaced by printed labels — nothing may be hover-only.

## Header-image system (what makes the set recognizable)

Format: 1200×630 (Substack social card). Shared scaffold across all four:

- bg `#E5E9EE`; a white card occupying the right ~55% carrying ONE
  schematic instrument reading drawn in the grammar above (unique per
  post); the boundary motif (teal double-line) crosses the full canvas
  height at the card's left edge in every header — same x-position,
  every post: the series signature.
- Left panel: series kicker in mono caps, tracking-wide,
  `COORDINATION MEMORY / FIELD NOTES` + post number `01–04` as a large
  Space Grotesk numeral in ink at 12% opacity behind the title.
- Title in Space Grotesk 600, ink, max 3 lines; one accent word per
  title may take the post's dominant hue (amber for 1, indigo for 2,
  teal for 3, green for 4 — the fixed semantic hue of each post's
  subject).
- No photography, no stock, no logos.

Per-post header readings: 1 — a verdict chip fading green→amber along a
time axis; 2 — two indigo writers converging on one dedup slot, one ack
returning; 3 — a prose sentence literally dressed over a server block
(a mono rule-line draped as a costume outline), the migration arrow
beneath; 4 — a 34-segment byte bar with 7 scattered highlights vs a
single composite chip.

## Diagram production rules

Inline diagrams: max width 1400px, white card on panel bg, 16px padding
grid, exported at 2×. Font sizes at export: title 28, labels 16, mono
chips 14. Alt text is mandatory and written as a measurement sentence
("Timeline showing a verdict marked current at hour 0 being read at
hour 279.7 against a shaded 72-hour window"). Each figure's caption
states the measurement date and, where relevant, merged-not-deployed
status — captions obey the same citation rules as prose.

## What this system never does

Never a rainbow or generated hues; never dual-axis anything; never a
padlock/shield motif (hygiene-not-security applies to imagery too);
never green checkmarks on anything unverified; never a robot; never
decorative code screenshots. If a figure can't state its one measurement
in a sentence, it doesn't ship.
