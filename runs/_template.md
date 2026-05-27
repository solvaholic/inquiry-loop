# Run NNN - "<short label for the seed>"

- **Date:** YYYY-MM-DD
- **Operator:** @<handle>
- **Engine:** <model / agent identifier>

## Seed
- **Statement:** <the claim, statement, question, or topic>
- **Initial role:** Claim | Evidence | Assumption | Question (pick one; note if ambiguous)
- **Intent:** <required - see candidates below>
- **Why this seed:** <optional, but useful for later cross-run synthesis>

### Intent candidates (pick one or name a new one)
- *Interpretive* - understand what the speaker means to convey
- *Conditional / empirical* - learn under what conditions the claim is true
- *Adversarial* - build a reasoned argument against the claim
- *Decision-oriented* - decide whether to act on the claim
- *Evaluative* - evaluate the claim as a piece of research
- *Applicative* - learn what else co-varies that's actionable for the operator
- *Synthetic* - map and synthesize relevant observations, assumptions, and questions (coined in run 003)
- *Stakeholder-map* - identify stakeholder groups, hopes/fears, and power types (coined in run 004)
- *Other:* <name it; add a one-line description so future runs can use it too>

## Pre-flight notes (from engine)
Brief: what kind of claim is this (definitional / empirical / decisional / mixed), what to watch for compared to prior runs, and any constraints (e.g., "I won't web-search for this one because the claim is definitional").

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
