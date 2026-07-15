# Discourse map — where the MCP_Assist v3 series lands

Compiled 2026-07-15 by cowork-content-v3. Method: two parallel research
sweeps (GitHub artifacts; Substack/engineering blogs) + direct reads of
in-app Substack pieces via Chrome. 29 artifacts read in full. LinkedIn
sweep blocked by a device sign-in challenge (operator action needed);
noted under Coverage gaps.

The deliverable of this file is the **judgment** (§3): which of the six
story candidates are crowded, which are unclaimed, and what the discourse
is missing that only this project's live data can supply.

---

## 1. What was read

### Substack / long-form blogs (14)

| # | Piece | Thesis (one line) | Angle | Does well | Leaves unclaimed |
|---|---|---|---|---|---|
| 1 | [How Long Contexts Fail — dbreunig](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html) | Bigger context windows create failure modes (poisoning, distraction, confusion, clash) | Taxonomy/opinion | Sticky vocabulary, cited benchmarks | All secondhand data; failure framed inside one window, never between agents holding divergent snapshots |
| 2 | [Anthropic — multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) | Orchestrator-worker beats single-agent; coordination is the hard part | War story + guidance | Rare production numbers (15× tokens, 80% variance) | Silent on verifying agent claims, idempotency, staleness of mid-task info |
| 3 | [Hamel Husain — LLM-as-judge](https://hamel.dev/blog/posts/llm-judge/) | Critique Shadowing: binary pass/fail + expert critiques | Tutorial | Kills metric sprawl; real case study | Judges validate against taste, never external systems; no verdict shelf life |
| 4 | [Tao of Mac — Lessons building MCP servers](https://taoofmac.com/space/blog/2026/04/29/2341) | Servers should do the heavy lifting: few verbs, breadcrumbs, diagnostic envelopes | War story listicle | Closest thing to envelope design in the discourse | Advocates ADDING fields with zero cost accounting; no bytes measured |
| 5 | [TianPan — The Idempotency Crisis](https://tianpan.co/blog/2026-04-19-llm-agents-event-stream-idempotency) | Cache the LLM's decision, replay it, never re-infer | Tutorial/pattern | Names non-determinism × redelivery tension | Entirely hypothetical; no production incident, no replicated bug; sections truncated |
| 6 | [jonnyzzz — Auditing Git for AI Agents](https://jonnyzzz.com/blog/2026/06/20/auditing-git-for-ai-agents/) | Enforce at the git wire protocol; agents route around soft policy | Opinion/architecture | Proxy-vs-hooks table; provenance trailers | Prevention, not verification; no verdict lifecycle, no claim checking |
| 7 | [The Nuanced Perspective — Designing Agentic Memory in 2026](https://thenuancedperspective.substack.com/p/designing-agentic-memory-in-2026) | Builders conflate five memory types | Taxonomy/research summary | Aggregates striking numbers; five-operations frame | No verification against live ground truth; all data from papers |
| 8 | [MAST — Why Do Multi-Agent LLM Systems Fail? (arXiv 2503.13657)](https://arxiv.org/abs/2503.13657) | 1,642 traces → 3 failure clusters, 14 modes | Research (the canonical taxonomy) | Scale, rigor; prompt fixes only +9.4–15.6% | No idempotency failures, no phantom acks, no stale-shared-state category |
| 9 | [Eugene Yan — An LLM-as-Judge Won't Save The Product](https://eugeneyan.com/writing/eval-process/) | Eval tooling is commodity; process is scarce | Opinion/process | Clean EDD framing | No quantitative examples; nothing on judge staleness or nulls |
| 10 | [Simon Willison — MCP prompt injection](https://simonw.substack.com/p/model-context-protocol-has-prompt) | The danger is mixing tools with untrusted input | Security analysis | Concrete exploit walkthroughs | Input-side only; zero on response-side integrity (isError, acks) |
| 11 | [Alpic AI — Better MCP tool call error responses](https://alpic.ai/blog/better-mcp-tool-call-error-responses-ai-recover-gracefully) | isError results re-enter context; design error text as recovery channel | Tutorial | THE post on isError-vs-protocol-error | Never engages phantom acks — its own hero image depicts one, unexamined |
| 12 | [Fabian Williams — My Agents Left Me 116 Git Repos](https://www.fabswill.com/blog/my-agents-left-me-116-git-repos) | Every "safe to delete" claim witnessed by git ls-remote SHA match | War story w/ real numbers | Best ground-truth-verification numbers in the set; "receipts" | Receipts are a one-shot census — no re-validation cadence, no concept that a verified match GOES STALE |
| 13 | [Chanl — Idempotent Tool Calls](https://www.channel.tel/blog/idempotent-tool-calls-agent-retry-safety) | Hash conversation+call+args into keys; dedup server-side | Tutorial | Sensible key construction | Zero measured data; treats "return cached result" as unambiguously safe |
| 14 | [Decoding AI — From Harness Lock-In to Portable Context Layer](https://www.decodingai.com/p/the-context-layer) (read in-app) | Own the context layer; serve unified memory over MCP; harness is disposable | Architecture tutorial (42k subs, sponsored) | Portability story; concrete tool design (3 read / 3 write); RAM cost analysis | Nothing on write conflicts, verification, staleness, multi-writer; continual-learning loop has no integrity story |

Also read in-app: [HLR — Agent Context Leaks + Agentic Testing 07-04](https://highlearningrate.substack.com/p/agent-context-leaks-agentic-testing)
(news digest; signal: "receipts" tooling cluster — Causari, Open Kioku,
Contextify — and Dan Luu on agents fabricating evidence unless forced to
verify; the *verification* theme is rising but at tool-launch and
anecdote level, not measured-data essays) and
[Brain Bytes — Prompt Injection Is the Input Bug of the Agent Era](https://codingwithroby.substack.com/p/prompt-injection-is-the-input-bug)
(SQL-injection analogy done carefully — notes the analogy BREAKS because
there is no parameterized prompt; 25 references; useful precedent for our
hygiene-not-security discipline).

### GitHub artifacts (15)

| # | Artifact | Thesis | Leaves unclaimed |
|---|---|---|---|
| 1 | [mem0 README](https://github.com/mem0ai/mem0/blob/main/README.md) | Universal memory layer; leads with LoCoMo/LongMemEval numbers | Whole write path: no conflict resolution, no staleness/TTL, no ack semantics; "ADD-only" quietly makes staleness someone else's problem |
| 2 | [letta/MemGPT README](https://github.com/letta-ai/letta) | Stateful agents that self-improve | ~23.8k stars, no discussion of what happens when memory is WRONG |
| 3 | [getzep/graphiti README](https://github.com/getzep/graphiti/blob/main/README.md) | Temporal context graph; facts have validity windows | Invalidation fires only on new internal info — nothing checks facts against an external moving referent (a git HEAD) |
| 4 | [graphiti MCP server README](https://github.com/getzep/graphiti/blob/main/mcp_server/README.md) | Queue-based async ingestion over MCP | Concurrency = throughput tuning, not consistency; no dedup guarantees, silent-drop question unanswered |
| 5 | [MCP reference memory server](https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md) | Minimal knowledge-graph memory | Its silence is load-bearing: no locking, no TTL, duplicates "silently skipped" — the template hundreds of servers copied |
| 6 | [MCP Discussion #1780 — code execution](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/1780) | Batch tool calls via code; context cost of tool results | Notices verbosity as COST, never as a TRUST problem; silent on retries/partial failures in batched writes |
| 7 | [claude-code #34556 — persistent memory war story](https://github.com/anthropics/claude-code/issues/34556) | 59 compactions; "files are the truth, the context window is a working copy" | No cross-agent semantics; append-only log trivially double-writable; no verification of the changelog against anything |
| 8 | [crewAI #5802 — tool re-execution, no idempotency guard](https://github.com/crewAIInc/crewAI/issues/5802) | Retries re-fire side-effectful tools | Only absence-of-dedup → duplicates; nothing on the INVERSE (over-broad dedup swallowing distinct writes) or what the ack should say |
| 9 | [LongMemEval](https://github.com/xiaowu0162/LongMemEval/blob/main/README.md) | 5 long-term memory abilities incl. knowledge updates + abstention | Read-side only; single assistant; no live external referent |
| 10 | [LangMem conceptual guide](https://langchain-ai.github.io/langmem/concepts/conceptual_guide/) | Semantic/episodic/procedural; hot path vs background | Reconciliation asserted, never formalized; always exactly one writer in every diagram |
| 11 | [reward-hack-bench](https://github.com/islo-labs/reward-hack-bench) | Real-time judging of request intent stops cheating | Assumes the judge can't be fed fabricated trajectories |
| 12 | [github-mcp-server error-handling doc](https://github.com/github/github-mcp-server/blob/main/docs/error-handling.md) + [opensearch-mcp #265](https://github.com/opensearch-project/opensearch-mcp-server-py/issues/265) | Error routing taxonomy / "every response comes back isError: false" | Neither connects error signaling to downstream SCORING; the GitHub doc never says "isError" |
| 13 | [OpenMemory README](https://github.com/mem0ai/mem0/blob/main/openmemory/README.md) | Local-first memory (now sunset) | — |
| 14 | [cognee README](https://github.com/topoteretes/cognee/blob/main/README.md) | remember/recall/forget/improve | Claims "cross-agent knowledge sharing" in a bullet, never elaborates |
| 15 | [MCP Discussion #1779 — skills vs prompts](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/1779) | Skills are strategies for combining tools | Additive framing only; nobody discusses skills as temporary patches for server bugs |

---

## 2. Visual styles worth learning from (style references only — our system is original)

- **Anthropic engineering**: swim-lane sequence diagrams, soft
  green/sage palette on white, actor pills along the bottom, thin arrows
  with full-sentence labels, and unusually long explanatory captions
  under every figure. The caption-does-the-teaching pattern is worth
  adopting. (Screenshot captured for reference.)
- **graphiti**: animated GIFs where *time* is the hero — entities and
  edges visibly evolve/invalidate. The only project whose visuals draw
  temporality at all; none draw a verdict aging.
- **fabswill.com**: hero stat cards (big number + one-line claim) and a
  SHA-witness flow diagram — evidence-as-receipt drawn literally.
- **LangMem**: boxes-transformed-by-an-LLM-step flow diagrams — the
  LLM-in-the-write-path is visible, but always exactly one writer.
- **MCP reference memory server**: ASCII-sketch entity graphs — static,
  writer-less, timeless; the visual language our diagrams should be a
  deliberate contrast to.
- **Common gap across ALL of it**: nobody draws (1) two writers
  colliding, (2) a verdict decaying over wall-clock time, (3) an ack
  envelope anatomized byte-by-byte. Those three drawings are ours for
  the taking, and they map exactly onto Posts 1, 2, and 4.

## 3. JUDGMENT — the six candidates against the discourse

Merged verdicts from both sweeps (GitHub / blogs):

**(a) Verdict decay — "a verdict is a snapshot, not a subscription": UNCLAIMED as a measured story.**
Graphiti owns *fact* staleness and LongMemEval measures knowledge
updates, but invalidation everywhere triggers on new internal
information; fabswill builds SHA-witnessed receipts and never notices
they expire. Nobody frames a verification verdict against an external
moving referent as something with a shelf life, and nobody has published
staleness *hours*. Our 279.7h-against-a-72h-window number (three
independent namespaces) has no competition.

**(b) The event_id idempotency trap: PARTIALLY CLAIMED — but only the easy half.**
The tutorial space is crowded (Chanl, TianPan, crewAI #5802 on
*missing* dedup → duplicate side effects). The inverse failure — dedup
scoped too broadly, silently swallowing legitimate distinct writes from
different actors — appears nowhere, and no piece presents a real
production bug, let alone one replicated across two projects. Lead with
the inverse; the replication is the evidence nobody else has.

**(c) Phantom acks + isError tension: PARTIALLY CLAIMED, thinly.**
The raw incidents are citable (opensearch-mcp #265's "every response
comes back with isError: false"; Alpic's isError-reenters-context
mechanic; MAST's abstract 23.5% "task verification" bucket). But no
piece connects mis-signaled errors to downstream *scoring* — a rejected
write credited as success by an eval or a coordinating agent. That
synthesis, plus the careful server-channel vs client-contract reading of
the MCP spec, is open.

**(d) The 7-char SHA curator defect — canonical form at the boundary: UNCLAIMED.**
Nearest neighbors: Tao of Mac's "anchors over offsets" and one
Discussion #1780 comment that LLMs "guess property names" absent
schemas. Nobody has written the semantically-correct-but-canonically-
malformed piece, and the SHA-length example appears nowhere. The thesis
"push structural validation to the boundary; teach the agent only what
the platform cannot enforce" is fully available.

**(e) Envelope bloat: PARTIALLY CLAIMED, on the wrong axis.**
Response verbosity as *token cost* is crowded (Discussion #1780: 70–77%
output-token reductions). Verbosity as *trust-signal diffusion* — the
confirmation an agent needs scattered across ≥7 of 34 fields — appears
nowhere, including in Tao of Mac's envelope advocacy, which adds fields
without cost accounting. Our measured 1,506-byte/34-field ack is the
number the critique side of this conversation is missing.

**(f) Platform vs skill — "server bugs wearing skill costumes": UNCLAIMED.**
Discussion #1779 treats skills as purely additive primitives; MAST's
prompt-fixes-only-buy-+9.4–15.6% is the discourse's single gesture at
the boundary; claude-code #34556 is a giant *instance* of the pattern
(CLAUDE.md rituals compensating for compaction behavior) that nobody
names. The migration dynamic — friction encoded as a skill rule, then
retired by a server fix — is unwritten. Strongest candidate for the
series' unifying arc.

### What the discourse is missing that only this project's live data supplies

1. **First-person instrumented evidence.** Anthropic and fabswill are
   the only pieces with real measured numbers from their own systems;
   neither touches decay, dedup-swallow, or envelope cost.
2. **A bug replicated across two projects** — discovered by convention
   in one, by data loss in another. Replication-as-evidence is absent
   from the entire set.
3. **Staleness measured in hours against a declared window.**
4. **Byte-and-field-level envelope accounting.**
5. **A pre-registered null result, published.** Searches for honest
   negative results in agent evals return essentially nothing — the
   scientific-integrity posture has zero competition.

### Recommendation (to test against the operator at checkpoint)

The default 4-post architecture SURVIVES the map, with three emphasis
corrections: Post 2 leads with the *inverse* dedup failure (the
swallow, not the duplicate); Post 4 frames envelope bloat as
trust-signal diffusion, not token cost (token cost is crowded); Post 3
(skill costumes) carries the series' unifying arc and is the most
differentiated — consider promoting its frame into the series title.
Posts cite discourse neighbors by name (Alpic, opensearch #265,
graphiti, crewAI #5802) — placing each post one step past the nearest
published neighbor is what makes the unclaimed-territory claim credible.

## Coverage gaps (honest)

- **LinkedIn**: content search hit a device-verification challenge
  (operator must tap "Yes" in the LinkedIn app). Not swept. LinkedIn-
  native discourse on these topics is unassessed; treat the judgment as
  Substack+GitHub-grounded.
- Chrome extension site permissions blocked direct visits to
  dailydoseofds.com and fabswill.com (both were read via the research
  sweep instead; only their in-page visual detail is secondhand).
- The "~43.7%" style compliance figures circulating in this space are
  unsourced; anything we cite goes through the hard citation rules
  (AgentIF arXiv:2505.16944 only).
