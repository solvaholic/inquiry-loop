# Run 009 - "fluoridated-water-caries"

- **Date:** 2026-07-11
- **Operator:** @solvaholic
- **Engine:** Claude Opus 4.8 (via GitHub Copilot CLI)

## Seed
- **Statement:** Children receiving fluoridated water had 35% fewer decayed, missing, and filled primary teeth and 26% fewer decayed, missing, and filled permanent teeth than children receiving unfluoridated water.
- **Initial role:** Evidence
- **Engine-task intent:** Conditional / empirical - learn under what conditions the claim is true.
- **Downstream purpose:** Adversarial - build a reasoned argument against the claim.
- **Operator stance toward the seed:** unfamiliar - testing something I don't hold; no domain expertise in dental epidemiology or water fluoridation.
- **Why this seed:** The operator wants to work the Evidence + Conditional pairing (Conditional/empirical has never been the primary engine-task in runs 001-008) and is curious to learn more about this evidence and the research behind it.

> **Note on the intent split:** this run uses the engine-task intent / downstream purpose split from `runs/_template.md`. Engine-task is Conditional/empirical (map the conditions under which the 35%/26% reductions hold, attenuate, or vanish); downstream purpose is Adversarial (harvest the failure/attenuation conditions into a reasoned counter-case). The split is load-bearing here: the two intents pull in different directions, and keeping them separate is the whole experiment (see pre-flight).

### Engine-task intent candidates (pick one or name a new one)
What kind of work should the engine do during the run?
- *Interpretive* - understand what the speaker means to convey
- **Conditional / empirical** - learn under what conditions the claim is true **(selected)**
- *Evaluative* - evaluate the claim as a piece of research
- *Synthetic* - map and synthesize relevant observations, assumptions, and questions (coined in run 003)
- *Stakeholder-map* - identify stakeholder groups, hopes/fears, and power types (coined in run 004)
- *Other:* <name it; add a one-line description>

### Downstream-purpose candidates (pick one, several, or none yet)
What does the operator plan to do with the output? Naming this up front helps the engine spot gateway moments and propose off-ramps rather than diverging further.
- **Adversarial** - build a reasoned argument against the claim **(selected)**
- *Decision-oriented* - decide whether to act on the claim.
- *Applicative* - act on what co-varies; carry findings into a downstream context
- *None stated yet* - operator wants to see what the engine-task surfaces before committing to a use
- *Other:* <name it>

## Pre-flight notes (from engine)

This is an **empirical** seed with a comparison-of-groups, dose-response structure (fluoridated vs. unfluoridated water; primary vs. permanent dentition; two effect sizes, 35% and 26%). It is the closest structural neighbor to run 002 (sleep/exam scores) of any seed so far. Three things make it distinct:

1. **Conditional/empirical is the primary engine-task for the first time.** It has been a named candidate in `engine-notes.md` ("Learn the conditions under which the claim is true") since the start, and run 002 flagged intent-sensitivity, but no run 001-008 has actually *run* with Conditional/empirical as the engine-task. The prediction: divergence should lean hard on *Conditions / boundaries* and *Evidence questions*, and the answer pass should produce a condition-map rather than a verdict. If it collapses to a P2-style verdict-with-confidence, that is itself a finding (the "Conditional sounds like Evaluative" drift).

2. **Role = Evidence, second use.** Run 008 (measles) established that Evidence-as-role pulls divergence toward *provenance*, *quality*, and *reach* rather than *truth*. This seed is not a raw datum like 008's case count; it is a *comparative effect-size finding* that embeds a study design. So the Evidence lens here should pull toward "what study or studies produced these two numbers, when, with what design, and how far do they generalize?" Watch whether Evidence + Conditional produces a different divergence shape than Evidence + Evaluative did in 008.

3. **The engine-task and downstream purpose deliberately pull against each other.** Conditional/empirical wants a neutral map of the whole condition-space, including the conditions under which the claim is *strong*. Adversarial wants a counter-case. The honest structure keeps the engine-task neutral through divergence and the answer pass, and lets the adversarial frame enter only at convergence and the off-ramp, where the operator harvests the *attenuation / failure* conditions. The failure mode to watch is **motivated conditionality**: the adversarial frame leaking into divergence so the run cherry-picks weakening conditions instead of mapping honestly. This is the analogue of the "fake-P7" caution in `seed-patterns.md`. If the engine catches itself doing this, it should flag it explicitly rather than smuggle it.

### Analytical spine to hold onto
"Under what conditions is the claim true" mixes two very different kinds of condition:
- **Moderators** - conditions that change the *real* size of the effect (fluoride dose/concentration, era relative to widespread fluoride toothpaste, baseline caries risk / SES, water-consumption behavior, age and dentition).
- **Confounders** - conditions under which the *observed* 35%/26% is spurious or overstated (SES differences between fluoridated and unfluoridated communities, diffusion / "halo" effect contaminating the control group, ecological study design, publication era and study quality).

Keeping moderators separate from confounders is the backbone of a usable condition-map. If they blur together, the map is noise. (Named in the quality gate below.)

### Engine-notes beliefs I'm leaning on
- **"Intent belongs in the seed [high]"** - and specifically that *which kind* of intent shapes different parts of the loop. This run is the first live test of Conditional/empirical as an engine-task.
- **"Definitional vs. empirical vs. normative claims behave differently [high]"** - empirical seed; expect *Conditions / boundaries* and *Evidence questions* to dominate, as in run 002.
- **"Initial role still matters, but its locus-shifting effect is operator-expertise-mediated [medium]"** - operator is *unfamiliar*, so the prune will not supply inline analytical constraints (no prune-as-answer-generation). Expect *prune-as-prioritization* (run 006 shape): the prune scopes and orders the answer cluster but does not carry content.
- **"Cluster by intent, not by category [high]"** - the answer pass should cluster around a single conditional sub-intent (e.g., "what makes the effect size shrink?"), not spread across categories.
- **"Web-search output is a lead, not a citation [high]"** - load-bearing here. The operator is unfamiliar and cannot supply ground truth, and the seed carries two specific effect sizes with a real provenance. Treat any numbers the search returns (including confirmation of the 35%/26% figures and any modifying-condition estimates) as leads to verify, never as citations.
- **"The loop produces its own gateways [medium]"** - watch for Evaluative (how good is the underlying evidence?), Applicative (does fluoridation still pay in a fluoride-toothpaste era?), and Decision-oriented (should a given community fluoridate?) surfacing as off-ramps rather than reasons to diverge further.
- **"Output medium may also follow intent [candidate]"** - predict the condition-map wants at least one table (conditions x effect-direction), i.e. mixed medium, not pure prose.

### Borrowed from prior runs
- **Run 002 (structural neighbor).** Empirical comparison-of-groups shape, dose-response question ("is 35%/26% a threshold or a curve?"), and the provenance-first discipline ("where did this claim come from?" is unusually load-bearing for empirical seeds - answer it early). Importing the *shape*, not the sleep/exam content. Note that run 002 stopped at divergence and never ran an answer pass, so there is no answer-pass precedent to borrow from it.
- **Run 008 (Evidence-role lens).** Borrowing the observation that Evidence-role pulls toward provenance/quality/reach. Caveat: run 008 lives on a parallel, unmerged branch and is not part of this branch's history; this is a name-reference to a run outside origin/main, flagged here for auditability. Not importing measles content, only the role-lens.
- **No prerequisite run on this seed.** This is a fresh seed with no upstream run to consume.

### Predicted output shape
- **A conditions / boundary map** of when the 35%/26% reductions hold, attenuate, or vanish, with moderators and confounders kept in separate columns. Prose plus at least one table.
- Likely axes: era (pre- vs. post-widespread-fluoride-toothpaste), baseline caries risk / SES, fluoride dose-response, water-consumption behavior, dentition (primary vs. permanent, which already differ in the seed: 35% vs. 26%), study-design quality, and diffusion / halo contamination of controls.
- **Not** a verdict-with-confidence (that would be the Evaluative collapse) and **not** an axis-map of decisions-to-commit (that is the Synthetic shape). It is an empirical condition-space map.
- Gateway intents likely surfaced: Evaluative, Applicative, Decision-oriented, plus a provenance/quality sub-thread from the Evidence role.
- Because Conditional/empirical has never been run, both the shape and the medium are genuine predictions, not safe bets. If the run produces something other than a condition-map, record what and why - that teaches the new pattern.

### Quality gate for this run
The run is worth doing (vs. wasted) if it:
1. Produces a condition-map that **separates effect-moderators (dose, era, baseline risk) from confounders (SES, diffusion/halo)** rather than lumping them.
2. Names **at least one condition under which the 35%/26% figures materially attenuate**, usable as an adversarial lever downstream.
3. Keeps the engine-task **neutral through divergence and the answer pass**, and explicitly flags any motivated-conditionality leakage rather than smuggling the adversarial frame in early.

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

**Pass 2 - inline constraints (operator expertise).** For each remaining question, ask: *do I already hold a constraint, partial answer, or hard fact that bears on this?* If yes, write it inline as a prune note. This is **prune-as-answer-generation** (run 005); it requires operator familiarity. Operator stance here is *unfamiliar*, so this pass is expected to be mostly empty - skip it honestly rather than fabricate constraints.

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

For this run the predicted shape is a **conditions / boundary map** (see pre-flight). State **confidence** explicitly (low / moderate / high) and what would change it. If the adversarial harvest happens here, keep it separate from the neutral condition-map so the reader can see the map before the counter-case built from it.

## Open questions / off-ramps
- Questions worth pursuing in a future run.
- *Gateway intents* the operator noticed - intents that this run made visible but didn't pursue.

## Process observations vs. prior runs
- What was different about how the loop behaved this time?
- Anything that should update `notes/engine-notes.md`? (Conditional/empirical is a new engine-task; Evidence + Conditional is a new pairing. This run should teach a new seed-pattern - name it.)
- Anything that contradicts a prior belief? Flag explicitly; resolving contradictions is more valuable than confirming patterns.

## What I'd do next
- Concrete next step or two. Stop when one is enough.
