# Series architecture (approved at checkpoint 1, 2026-07-15)

Four posts. Voice per research/voice-card.md (approved as-is). Emphasis
corrections from the discourse map applied: Post 2 leads with the
swallowed-write (inverse dedup) failure; Post 4 frames envelope bloat as
trust-signal diffusion, not token cost. Post 3 carries the series arc.

| # | Working title | The one claim | Draws on | Length | Diagram |
|---|---|---|---|---|---|
| 1 | A verdict is a snapshot, not a subscription | A verdict is only true at the instant it was computed; serving verdicts without age eventually serves a confident lie | Verdict-decay findings (279.7h/72h, three namespaces; 07-14 stale-snapshot incident); v3 items 2 & 5 | ~1,400 | "The half-life of a verdict" — verdict aging on a timeline against a moving world |
| 2 | Two projects, one bug | Idempotency machinery that acks success for a write it didn't perform is data loss in a safety feature's uniform; replication is the evidence | event_id trap (convention in one project, data loss in another); IETF idempotency draft + RFC 8785; v3 items 3-4 | ~1,500 | "One key, two writers" — two distinct payloads entering one dedup scope |
| 3 | Server bugs wearing skill costumes | If a rule can be validated deterministically it belongs in the platform; a format-policing skill rule is an undiagnosed server bug | 7-char SHA defect + file:line attribution; AgentIF numbers; v3 item 1; arc: posts 1-2's fixes re-read as costume retirements | ~1,600 | "The costume pipeline" — friction → skill rule → server fix → rule retired |
| 4 | 1,506 bytes to say OK | An ack is a measurement instrument; scattered trust signals make agents misread failure as success | Envelope baseline (1,506B/34 fields); phantom acks + MCP isError; v3 items 3 & 8; honest-eval posture incl. the pre-registered null | ~1,500 | "Anatomy of an ack" — 34 fields drawn to byte-scale, 7 trust fragments highlighted, composite alternative |

Reading order is publication order; each post stands alone but 3 re-reads
1-2 and 4 closes the instrumentation frame. Hard citation rules are
enforced in the prose (no ~43.7%; AgentIF with IDs; null beside the
headline; merged-not-deployed; hygiene-not-security) — see the SOURCE TAGS
comment block at the foot of each draft for per-number provenance.
