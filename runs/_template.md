# Run NNN - "<short label for the seed>"

- **Date:** YYYY-MM-DD
- **Operator:** @<handle>
- **Engine:** <model / agent identifier>

## Seed
- **Statement:** <the claim, statement, question, or topic>
- **Initial role:** Claim | Evidence | Assumption | Question (pick one; note if ambiguous)
- **Engine-task intent:** <required - what should the run *do*? See candidates below>
- **Downstream purpose:** <optional but encouraged - what will the operator *do with the output*? See candidates below. Use "none stated yet" if you genuinely don't know.>
- **Operator stance toward the seed:** familiar | weakly-held | unfamiliar | n/a (familiarity-irrelevant)
- **Why this seed:** <optional, but useful for later cross-run synthesis>

> **Note on the intent split:** earlier runs (001-006) used a single "Intent" field that mixed two things: what the *engine* does in the run, and what the *operator* will do with the output. Splitting them into engine-task intent and downstream purpose is a [candidate] hypothesis as of run 007. The rationale: `notes/engine-notes.md` establishes that "intent belongs in the seed" because without it the same claim diverges generically - but runs 003-006 showed that *which kind* of intent (engine-task vs. downstream use) shapes different parts of the loop (divergence categories vs. convergence shape and off-ramps). If the split feels forced for your seed, collapse them and note that in the run.

### Engine-task intent candidates (pick one or name a new one)
What kind of work should the engine do during the run?
- *Interpretive* - understand what the speaker means to convey
- *Conditional / empirical* - learn under what conditions the claim is true
- *Evaluative* - evaluate the claim as a piece of research
- *Synthetic* - map and synthesize relevant observations, assumptions, and questions (coined in run 003)
- *Stakeholder-map* - identify stakeholder groups, hopes/fears, and power types (coined in run 004)
- *Other:* <name it; add a one-line description>

### Downstream-purpose candidates (pick one, several, or none yet)
What does the operator plan to do with the output? Naming this up front helps the engine spot gateway moments and propose off-ramps rather than diverging further.
- *Adversarial* - build a reasoned argument against the claim
- *Decision-oriented* - decide whether to act on the claim. **Note:** in runs 005 and 006, decision-oriented also shaped the engine-task itself; expect output shape to follow operator stance (P7 vs. P7' in `notes/seed-patterns.md`).
- *Applicative* - act on what co-varies; carry findings into a downstream context
- *None stated yet* - operator wants to see what the engine-task surfaces before committing to a use
- *Other:* <name it>

## Pre-flight notes (from engine)
Brief: what kind of claim is this (definitional / empirical / decisional / mixed), what to watch for compared to prior runs, what's being borrowed from prior runs by name, and any constraints (e.g., "I won't web-search for this one because the claim is definitional").

If the run was seeded via the `solv-seed-inquiry-loop` skill, much of this section should already be filled in. Verify it still reads right before diverging.

### Quality gate for this run
What would make this run *worth doing* vs. wasted? Name 1-3 concrete criteria up front (e.g., "produces at least one meta-edge between answers", "names a concrete tripwire the operator can monitor", "surfaces a gateway intent the operator hadn't considered"). This makes the run auditable in retrospect and tests the [candidate] "quality gate at intake" idea from `engine-notes.md`.

## Diverge - Round 1 questions

Tag questions by category. The categories below are *suggestions from prior runs*, not a fixed list. Skip ones that don't fit, invent new ones if needed. Note any new categories at the bottom of this section.

Operator: cross out junk (`~~strikethrough~~` or ❌), star (★) what's worth pursuing, add anything missing.

### Probe the terms (what must be true for this to even parse?)
1. ...

### Follows-from (if true, then...)
2. ...

### Conditions / boundaries (when does this hold and when doesn't it?)
3. ...

### Evidence questions (what would settle this?)
4. ...

### Competing / nuanced claims
5. ...

### Test-the-assumption / self-checks
6. ...

### Generative (what does this claim let us do?)
7. ...

### New categories invented this run
- *<name>*: <one-line description of what kinds of questions go here>

## Operator notes / prune

Work through the questions in passes. The passes are *prompts*, not a rigid procedure - skip any that don't apply.

**Pass 1 - strike.** Cross out (`~~strikethrough~~` or ❌) questions that are off-target for the engine-task intent or obviously low-quality.

**Pass 2 - inline constraints (operator expertise).** For each remaining question, ask: *do I already hold a constraint, partial answer, or hard fact that bears on this?* If yes, write it inline as a prune note. This is **prune-as-answer-generation** (run 005); it requires operator familiarity. If you don't have expertise on this seed, skip this pass honestly - don't fabricate constraints. (See P7 vs. P7' in `notes/seed-patterns.md`.)

**Pass 3 - dependencies.** Tag dependencies between questions:
- *intra-round* - "Q7 scales with Q1" (run 003 shape)
- *inter-round* - "Q20 needs the output of a different run before it's productive" (run 004 shape)

**Pass 4 - star the cluster.** Star (★) 3-5 questions that *share a sub-intent* for the answer pass. Mark the rest as "later" rather than struck - they may seed a follow-on run.

**Pass 5 - prune-time questions.** While pruning, did *new* questions or constraints occur to you that aren't in the diverge set? Capture them here. These are findings in their own right (`engine-notes.md`: "Prune-time questions are themselves findings").

### Prune

- ...

## Answer pass - Round 1

Cluster of 3-5 questions chosen *because they share an intent*, not because they're spread across categories. List which questions and why this cluster.

**Cluster:** Q?, Q?, Q?
**Why this cluster:** <one sentence tying back to the seed's intent>

### A? - <short label>
...

### A? - <short label>
...

(...continue for each answer in the cluster.)

## Interactions between answers
The thing to watch for: how does each answer *reframe, deflate, support, contextualize, or change the meaning of* the other answers? Free-form. Don't force the language below if a different relationship is the right one.

Reference vocabulary (candidate or stronger, not exhaustive):
- *contextualizes* - reframes what another answer is about
- *makes-central* - turns a side-issue into the main concern
- *deflates* - reduces the weight of another answer
- *partially-supports* - gives partial warrant without settling
- *reframes* - changes the meaning of a node, not just its truth value
- *symmetrizes* [medium] - same move applied to opposite sides of a ledger, jointly recasting the problem as two-sided
- *operationalizes* [medium] - converts a criterion in one answer into something monitorable or actionable
- *constrains-the-decidability* [candidate] - changes whether another answer can be decided at all without further slot-filling

If a new edge type shows up here, name it and add it to `notes/engine-notes.md` after the run.

## Convergence / verdict
Match the output shape to the intent:
- *Evaluative* → verdict with confidence level
- *Adversarial* → strongest counter-argument with the seams visible
- *Interpretive* → map of what the claim could mean and which reading the operator favors
- *Decision-oriented* (Assumption seed, familiar operator) → confidence-and-risk with **precondition-monitoring tripwires** (run 005)
- *Decision-oriented* (Assumption seed, less-familiar operator) → **decidability-reframe + verdict-with-conditions** (run 006)
- *Applicative* → list of actionable factors with provenance
- *Synthetic* → axis map (run 003)
- *Stakeholder-map* → tabular atlas - cast list, hopes/fears, power tables (run 004)
- *Other* → say what shape fits

State **confidence** explicitly (low / moderate / high) and what would change it.

## Open questions / off-ramps
- Questions worth pursuing in a future run.
- *Gateway intents* the operator noticed - intents that this run made visible but didn't pursue.

## Process observations vs. prior runs
- What was different about how the loop behaved this time?
- Anything that should update `notes/engine-notes.md`?
- Anything that contradicts a prior belief? Flag explicitly; resolving contradictions is more valuable than confirming patterns.

## What I'd do next
- Concrete next step or two. Stop when one is enough.
