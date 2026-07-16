# PR: MCP_Assist v3 post series — research, drafts, visual system

Editorial and visual foundation for the 4-post series on the MCP_Assist
coordination-memory server: cross-namespace findings + the v3 Phase 0–1
enhancements they drove.

## What's in this branch

- `research/discourse-map.md` — 29 artifacts read (Substack/blogs/GitHub);
  judgment: verdict decay, the 7-char SHA story, and platform-vs-skill are
  unclaimed territory; idempotency and envelope stories are half-claimed —
  the unwritten halves (swallowed writes, trust-signal diffusion) are ours.
- `research/voice-card.md` — approved drafting voice (checkpoint 1).
- `drafts/series-architecture.md` + `drafts/post-{1..4}-*.md` — four
  drafts, ~1,200–1,400 words prose each, one claim per post, per-number
  source tags in an HTML comment at the foot of each file.
- `design/visual-system.md` — palette (validated for CVD/contrast, light +
  dark), typography, diagram grammar, header-image system.
- `design/brief-post-{1..4}.md` — hero + inline diagram per post.
- `design/exports/` — v0 assets: series header system (all four 1200×630
  cards) and Post 1's hero + inline diagram. Mirrored to the claude.ai
  Design project "MCP_Assist v3 Post Series" for iteration.

## Fact discipline (verify against these, not against memory)

Facts are drawn ONLY from: (1) the operator brief's inherited-facts
section, (2) `CLAUDE_CODE_PROMPT_v3-phase0-1.md` (content-addressed in
MCP_Assist, artifact sha256 `2958e91f…b94b45`, hash-verified), (3)
read-only keys in `dev/mcp-assist-memory` (`validation/*`,
`build/v3-phase0-1-complete`, `baton/replit-deploy`),
(4) `research/discourse-map.md` for discourse characterizations.

Hard rules enforced in the prose: no ~43.7% figure (AgentIF
arXiv:2505.16944 numbers instead: CSR 59.8%, ISR 27.2%, tool sub-30%);
the 100%-vs-64.8% number appears only beside its caveats and the
pre-registered skill-transfer-v1 null; the 7-char defect is "repaired in
the store 2026-07-13; code fix merged (PR #12, merge
`60cf432d203d948bea42fb3649592656859e51d4`, 330 tests), NOT deployed" —
no post claims the fix is live; quarantine/delimiters are hygiene, not
security. Items needing operator sign-off are marked `[OPERATOR: confirm]`
in the source-tag blocks.

## Review order

1. `research/discourse-map.md` §3 (the judgment) — confirms the angle.
2. `drafts/post-1-verdict-snapshot.md` — the publication candidate.
3. Remaining drafts in order; check each `[OPERATOR: confirm]`.
4. `design/visual-system.md` + briefs; then the exports.

Publishing is out of scope for this PR and remains operator-only.
