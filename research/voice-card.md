# Voice card — MCP_Assist v3 series

Derived per the operator's revised instruction: not an imitation of any
existing publication, but a voice built from (1) the prose already in
the project's own documents — the findings brief, the v3 plan, the
validation entries, which have a strong native register — and (2) the
discourse map's evidence about what works and what is worn out in this
space. One page. The test for every drafted paragraph: *would this
sentence survive being stored as a claim with provenance?*

## The register in one sentence

A practitioner reading their own instruments: terse, evidence-tagged,
gated, dry — and quietly confident because every number in the piece
can be re-derived by the reader.

## Sentence rhythm

- Short declaratives carry the argument. One idea per sentence.
  Periods over semicolons.
- The long sentence is *earned* and used for mechanism ("the dedup key
  was scoped to namespace and actor, so the second writer's
  legitimately distinct write returned the first writer's ack, and
  nothing anywhere said so").
- Paragraphs are short (2–5 sentences) and each ends on the load-
  bearing clause, not a transition.
- em-dashes for the turn of the knife; colons for the reveal.

## Characteristic openers

- Open with the incident or the measurement, never the thesis:
  "On July 14 a context pack read a verdict that was 279.7 hours old."
- Or with the false belief: "We thought the fix was live. The store
  said so."
- NEVER open with: "In the world of AI agents…", "As LLMs become more
  powerful…", a definition, or a rhetorical question.

## How numbers are handled

- Every number arrives with its date and its origin: "1,506 bytes,
  34 top-level fields, measured 2026-07-15 against a 320-byte value."
- Numbers are never rounded for drama; 279.7h is not "nearly 300 hours".
- A number without provenance is cut or flagged, not softened.
- One number per sentence. Two numbers in one sentence only when they
  are being compared — and then the comparison IS the sentence.

## How caveats are handled

- Caveats are load-bearing content, in the body, not footnote apology.
  The null result is part of the story, told with the same posture as
  the wins.
- Named precisely: "hygiene, not security"; "merged, not deployed";
  "local evidence, never a verification gate". The distinction words do
  the work.
- The reader is never reassured. They are shown the gate and told
  whether it passed.

## First-person policy

- "We/I" for what was done and decided ("we scoped the key wrong").
- Impersonal for what the system does ("the server canonicalizes at
  the boundary").
- Own the bugs in first person; describe the fixes in system voice.
  This split is the honesty posture, made grammatical.

## What this voice never does

- Never claims novelty in adjectives — differentiation is carried by
  the data ("here is the byte count") and the citations to nearest
  neighbors, not by "unlike other posts…".
- Never uses: "game-changer", "the future of", "simply", "just",
  "powerful", "seamless", "robust" (unqualified), exclamation marks,
  emoji.
- Never hides a failure in a subordinate clause.
- Never cites the unsourced ~43.7% figure; AgentIF numbers arrive with
  their benchmark name and arXiv ID inline.
- Never says "production-ready", "battle-tested", or "secure" about
  its own quarantine/delimiter mechanics — those are hygiene.
- Never ends on a call to action; ends on the sharpest remaining
  question or the plainest statement of what is now true.

## Discourse-derived contrasts (why this voice, given the map)

- The space's tutorials are prescriptive and hypothetical; this voice
  is forensic and instrumented. Where they say "you should", we say
  "we measured".
- The space's war stories (Anthropic, fabswill, claude-code #34556)
  win on real numbers with plain declaratives — that pattern is
  adopted and pushed one step: numbers plus *provenance for the
  numbers*.
- The newsletter register (importance scores, hype-hedge-hype) and the
  sponsored-tutorial register (both mapped) are anti-patterns here.
- Figure captions teach (Anthropic pattern): every diagram caption is
  2–4 full sentences that could stand alone.

## Micro-samples (calibration)

Wrong: "Stale data is one of the biggest challenges facing multi-agent
systems today."
Right: "The verdict was correct on July 3rd. Nobody asked it again
until July 15th."

Wrong: "Our innovative canonicalization approach ensures data
integrity at the write boundary!"
Right: "The curator wrote `398b38a`. Every exact-match consumer
downstream now disagreed about a fact that was true."

Wrong: "Interestingly, the skill-transfer experiment yielded mixed
results, though the headline number was strong."
Right: "The headline number was 100% versus 64.8%. The pre-registered
replication returned null. Both facts ship in the same sentence,
because that is the point of pre-registering."
