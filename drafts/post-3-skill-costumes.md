# Server bugs wearing skill costumes

<!--
SERIES: MCP_Assist v3 — post 3 of 4 (arc-carrier)
ONE CLAIM: If a rule can be checked deterministically, it belongs in the
platform; a skill rule that polices data format is a server bug that hasn't
been diagnosed yet.
DRAWS ON: the 7-char SHA curator defect (repaired in-store 2026-07-13; code
fix merged in v3); validation/sha-attribution (file:line attribution);
AgentIF numbers per the hard citation rules; v3 work item 1 (sha_equiv).
TARGET: ~1,600 words. STATUS: draft for operator review.
DIAGRAM: "The costume pipeline" — see design/brief-post-3.md.
-->

An LLM curator, consolidating a finished session into durable memory, wrote
a milestone record and pinned it to a commit: `398b38a`. Seven characters.
Any git user would nod — that is what a short sha looks like, that is what
git itself prints, that is what GitHub shows in its UI. The sha was real,
the commit existed, the fact was true.

Downstream, half our verification machinery disagreed about it.

## One value, two readers

The store's reconciler — the component that checks claims against live
GitHub — handled the prefix fine. Its comparison function, `sha_match()` in
`storage/reconcile.py` (lines 34–45 at the pre-fix head `0d0fe9b2`), was
prefix-aware: case-insensitive, minimum seven characters. Asked whether
`398b38a` matched the full 40-character commit it prefixed, it said yes.
Verdict: `current`.

The store's health scan — the component that flags entries pinned to
outdated commits — is string-strict. Its stale projection
(`storage/postgres.py:911-919`, same head) compares `repo_sha` values with
`!=`, against the namespace's most recently observed sha. Asked whether
`398b38a` equals `398b38aef9d0ce1636993c2be6e3b617a3b3e8b2`, it said no.
Verdict: stale.

We confirmed the split with a live 2×2 probe: a claim pinned to a 7-char
prefix of the current head came back `current` from reconciliation and
stale from health, simultaneously; the full 40-character control came back
clean from both. One semantically correct value; two exact-match consumers;
two different answers about the same fact. And the write path that let the
value in — traced through the curation flow down to where meta fields are
projected into indexed columns (`_split_meta`, `postgres.py:136-145`) —
canonicalized nothing and validated nothing. The value went in as written,
malformed and true.

This is a failure class that deserves a name: **semantically correct,
canonically malformed.** The model did not hallucinate. It emitted exactly
what its training distribution says a commit reference looks like. The
defect is not in the value's meaning but in its *form* — and exact-match
consumers eat form, not meaning.

## The costume

Here is the moment this post is actually about. When we found the defect,
the reflexive fix was one sentence in the curator's instructions: *always
write full 40-character shas.*

Look at what that sentence is. It is input validation, implemented in
prose, executed by a language model, enforced by hope. It has the shape of
a skill — guidance that makes an agent behave better — but it is doing a
job that a platform does with a regex and a resolver. It is a server bug
wearing a skill costume.

The costume is convincing because it works at first. Add the rule, watch
the next few curator runs emit full shas, close the ticket. What the
costume hides is the enforcement budget you have silently committed to:
every future model, every future session, every context-pressured
summarization pass must re-derive or re-read and then actually obey that
sentence, forever, with no mechanical backstop when one of them doesn't.

The best measured numbers we have on instruction-following as an
enforcement mechanism come from AgentIF (arXiv:2505.16944), a benchmark of
instruction-following in realistic agentic settings. The best model
measured achieved a Constraint Success Rate of 59.8% — individual
constraints, held individually. Instruction Success Rate — *all*
constraints of an instruction held simultaneously — topped out at 27.2%.
Tool-related constraints, the exact category a write-a-40-char-sha rule
belongs to, scored below 30% for most models measured. Whatever those
numbers become as models improve, they are not the numbers of an
enforcement mechanism. They are the numbers of a strong prior with a fat
error tail — and a memory store's integrity invariants cannot live in an
error tail.

## The migration

The durable fix moved the rule across the boundary. v3 ships a shared
`sha_equiv` module: abbreviated hex is accepted at the write boundary,
resolved to the canonical 40-character form when GitHub is reachable, and
stored with both the original reference and the resolution; non-hex and
ambiguous prefixes are rejected with distinct errors. The reconciler and
the write-time advisory adopt the module with behavior unchanged; the
health scan's strict comparison now runs over canonicalized values, so the
2×2 probe that exposed the split becomes a regression fixture — a prefix
claim must reconcile identically across every consumer, forever. (The
drift scanner needed no fix: it compares content hashes, not shas — there
was no rule there to unify, and inventing one would have been its own bug.)

Note what the skill rule becomes after the migration: unnecessary. Not
wrong — a curator that writes full shas still saves a resolver round-trip —
but no longer load-bearing. The sentence can leave the prompt. The
enforcement budget drops to zero, because the boundary now enforces
structurally what the sentence could only request rhetorically.

That is the general pattern, and once you have the pattern you find the
wardrobe. The dedup-swallow bug from post 2 wore a costume first: *never
share an actor string between a subject and its instrument* — a convention
sentence doing a fingerprint's job, retired by the RFC 8785 fingerprint at
the boundary. The verdict-decay failure from post 1 wore one too: *always
check the verdict's timestamp before trusting it* — a diligence rule
retired by `age_hours` computed at read time. Three frictions, three prose
patches, three server fixes. The skill layer was functioning as our bug
tracker; we just hadn't been reading it that way.

## The dividing line

None of this argues that skills are a smell. It argues for a sorting rule:

**If a rule can be validated deterministically, it belongs in the
platform. Teach the agent only what the platform cannot enforce.**

Sha format is checkable by regex and resolvable by API: platform. Payload
identity is computable by canonical hash: platform. Verdict age is a
subtraction: platform. But *which* commit a milestone should pin, whether a
finding is worth persisting at all, how much context a summary should keep
— no validator can hold those. Judgment stays in the skill layer; format
never should have been there.

The sorting rule also explains why the costume failure mode is so common
in agent systems right now. Skills are deployed in minutes; server changes
take days and a migration plan. Under deadline, every friction becomes a
sentence in a prompt first. That is fine — a skill rule is an excellent
*diagnostic*, a cheap way to confirm you've understood a failure before
you build its real fix. The dysfunction is only in stopping there: in
letting the costume become the permanent uniform, accumulating prompt
sentences that are actually a backlog of unbuilt validators.

Our operational translation: every convention sentence in our skills now
gets audited with one question — *could a validator hold this rule
instead?* Each yes is a platform ticket, and the sentence carries its
retirement condition with it.

## Status, precisely

Because this series runs on the discipline it describes: the defective
store entry was repaired on 2026-07-13 — superseded by a revision carrying
the full 40-character sha — so the *data* healed before the code did. The
`sha_equiv` code fix is merged: PR #12 into main, 2026-07-15, 330 tests
passing, the 2×2 probe among them as a fixture. It is not deployed. The
production write boundary will reject a malformed sha only after the
deployment's post-deploy probe — the same prefix-claim scenario, run
against the live server — passes. Until that probe passes, the honest
sentence is: the defect class is fixed in the branch and on main, and the
costume still hangs in production's wardrobe.

One more residue, kept because it is instructive: the July 13th repair
wrote the corrected revision without a lineage link back to the defective
one it superseded. The store healed, but the *history of the healing* has a
gap — you can find the defect and the repair, but nothing machine-readable
says the second exists because of the first. Provenance discipline has to
hold even when — especially when — you are fixing the thing that
provenance is for.

A model wrote seven characters where a machine needed forty, and it was
right about everything except the part machines check. The fix was never
going to be a better sentence. It was a boundary that makes the sentence
unnecessary.

<!--
SOURCE TAGS (for operator fact-check, not for publication):
- Curator defect shape (claude-opus-4-1 curator, repo_sha column "398b38a", kind=claim rev 1; superseded 2026-07-13T18:31:45Z by rev 2 kind=knowledge with full 40-char milestone_sha 398b38aef9d0ce1636993c2be6e3b617a3b3e8b2; derived_from null residue): CLAUDE_CODE_PROMPT S6 + validation/world-refresh rev 2. Curator model id reproduced as recorded in the store, not independently verified.
- file:line attributions at pre-fix head 0d0fe9b291c9b3eaeb413d6a2617be8e6b70fb8b (sha_match reconcile.py:34-45/_MIN_SHA_LEN :31/reconcile_claim :171,:183; health postgres.py:911-919; drift 1080-1116; _split_meta 136-145; curate 1306-1374/1240-1270) + live 2x2 probe: validation/sha-attribution rev 1. Lines cited AT THAT HEAD; post-merge line numbers differ.
- AgentIF numbers (CSR 59.8%, ISR 27.2%, tool constraints sub-30%; arXiv:2505.16944): validation/literature-ledger rev 1 (V7). The ~43.7% figure is unsourced and is NOT used.
- v3 item 1 (sha_equiv scope incl. drift_scan out-of-scope): CLAUDE_CODE_PROMPT work item 1.
- Merged-not-deployed status: build/v3-phase0-1-complete rev 2 + baton/replit-deploy rev 2 (probe A gate).
-->
