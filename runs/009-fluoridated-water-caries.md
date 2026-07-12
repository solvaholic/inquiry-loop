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
❌ 1. "Fluoridated water" - at what concentration? Community water fluoridation targets ~0.7 mg/L (US, post-2015) but historically ran 0.7-1.2 mg/L. Is the contrast "optimally fluoridated" vs. "zero," or "more" vs. "less" fluoride? The dose defines the comparison.
2. "decayed, missing, and filled" teeth - is 35%/26% a reduction in the *mean count* (dmft/DMFT), in *prevalence* (share caries-free), or in some index? A percent reduction in a mean is highly sensitive to the baseline it is taken from.
❌ 3. "Children receiving" fluoridated water - receiving how? Residence in a fluoridated community vs. actually drinking the water vs. duration of exposure since birth. "Receiving" hides an exposure-measurement decision.
4. Is this one study's two numbers, or a pooled average across many studies and eras? "Children receiving X vs. Y" could be a single cohort or a meta-analytic mean spanning decades.
* 5. Is the claim causal (fluoride -> fewer caries) or a bare observed association? The English is a comparison; the downstream use will lean on the causal reading. Which is intended reshapes everything below.

### Provenance, quality & reach (Evidence-role lens: where did these two numbers come from, and how far do they travel?)
6. What specific study or synthesis produced the *paired* figures 35% (primary) and 26% (permanent)? A single survey, a national cohort, or a systematic review's pooled estimate? (Provenance-first, per run 002.)
❌ 7. When was the underlying data collected - before or after fluoride toothpaste became widespread (~1975+)? The era is both a provenance fact and a moderator (see Conditions).
8. What design generated it - ecological (community-level), cross-sectional, prospective cohort, or a systematic review (e.g., the CWF reviews Cochrane assembled)? Design bounds how much causal weight the number can carry.
❌ 9. How was caries measured, and by whom - calibrated examiners, radiographs, or survey report? Diagnostic threshold and method change the count and therefore the percent reduction.
* 10. What population and setting does the figure generalize to - which country, water source, dental-care access, dietary-sugar profile? Reach question: does a number from one context transfer to another?
❌ 11. Is 35%/26% an average that conceals heterogeneity across included studies (wide confidence intervals, high I-squared)? A pooled mean can look stable while its components disagree.

### Conditions / boundaries - MODERATORS (conditions that change the *real* size of the effect)
❌ 12. Dose-response: threshold or curve? How does the reduction change across 0.7 vs. 1.0 vs. 1.2 mg/L, and does it plateau (or invert, via fluorosis trade-offs) at higher concentrations?
13. Era / co-intervention: does the effect shrink once fluoride toothpaste, rinses, and professional topical fluoride are widespread? The marginal benefit of fluoridated *water* may attenuate when fluoride reaches teeth by other routes.
* 14. Baseline caries risk / SES: is the reduction larger in high-caries (high-sugar, low-access) populations and smaller where baseline caries is already low? A 35% cut off a large base is a different thing from 35% off a small one.
❌ 15. Dentition: the seed already splits 35% (primary) vs. 26% (permanent). What drives the gap - exposure duration, enamel maturation, or the shorter time permanent teeth have been at risk in a child sample?
16. Water-consumption behavior: does the effect depend on how much tap water children actually drink vs. bottled water, sugary drinks, or infant feeding mode? Behavior moderates the dose actually delivered.
❌ 17. Age at exposure onset and its duration (lifetime residence vs. recent move): does continuous-since-birth exposure produce a larger reduction than partial exposure?

### Confounders / attribution (conditions under which the *observed* 35%/26% is mis-estimated - in *either* direction)
* 18. SES confounding: fluoridated and unfluoridated communities often differ in income, dental-care access, and diet. Does adjusting for SES shrink the gap, or is it already controlled? Could bias the estimate up or down.
❌ 19. Diffusion / "halo" effect: fluoride reaches control communities via bottled drinks and food/beverages processed in fluoridated areas, contaminating the "unfluoridated" group. This biases the observed contrast *toward null* - meaning the true effect could be *larger* than 35%/26%. (Neutrality check: a confounder that works against the claim's size.)
20. Ecological fallacy: if the comparison is community-level, the community-average association may not reflect the individual-level effect. Does individual-level data reproduce the reductions?
❌ 21. Study-quality / publication effects: do the large old ecological studies differ systematically from newer, better-controlled ones? Do higher-quality studies report smaller - or larger - effects?
22. Reverse-causation / selection: do families sort into or out of fluoridated communities in ways correlated with dental health (mobility, dental attitudes)?

### Evidence questions (what would settle the condition-map?)
23. What data would cleanly separate a moderator (era) from a confounder (diffusion)? e.g., individual-level fluoride-exposure biomarkers, or natural experiments that vary one without the other.
❌ 24. Are there fluoridation-*cessation* natural experiments (communities that stopped fluoridating - e.g., Calgary, Juneau) and what did caries do afterward? These are among the strongest available designs for causal weight.

### Competing / nuanced claims
25. "Fluoridated water's marginal effect is near-zero where fluoride toothpaste is universal, but material where it is not" - a moderation claim that splits the condition-space in two rather than affirming or denying the seed.
❌ 26. "Relative reduction persists but *absolute* reduction has shrunk as overall caries fell" - both can be true. Which does the seed's 35%/26% describe, and which matters downstream?
❌ 27. "It's topical, not systemic" - modern understanding is that fluoride acts mostly post-eruption/topically. Does that reframe water as one delivery vehicle among several rather than a privileged one?

### Follows-from (if true, then...)
28. If the reduction is genuinely dose-dependent, then communities at the low end of the concentration range should show proportionally smaller reductions - a testable implication.
* 29. If diffusion contaminates controls, then the *measured* effect should have declined over time as processed-food/beverage distribution widened - a decline that is distinguishable from, but easily confounded with, the toothpaste-era explanation.

### Test-the-assumption / self-checks
30. Assumes the two groups are otherwise comparable; in observational fluoridation data they rarely are. What is the single strongest alternative explanation for the gap?
* 31. **Motivated-conditionality self-check (this run's named failure mode):** am I over-populating the *weakening* conditions (confounders, era-attenuation) because the downstream purpose is Adversarial, and under-populating the conditions under which the effect is *robust or larger* (diffusion-toward-null, high-baseline-risk populations without toothpaste)? Flag if the map tilts *before* the operator prunes rather than smuggling the tilt in.

### Generative (what does this claim let us do?)
32. If the condition-map holds, it becomes a targeting rule: predict *which communities today* would still gain materially from water fluoridation (low toothpaste use, high baseline caries, low bottled-water use) vs. which would gain little.

### New categories invented this run
- *Provenance, quality & reach*: Evidence-role questions about where the two numbers came from, by what design and measurement, and how far they generalize. Distinct from *Evidence questions (what would settle this?)*, which is forward-looking; this is backward-looking at the existing datum's origin. Motivated by run 008's finding that Evidence-as-role pulls divergence toward provenance/quality/reach.
- *Confounders / attribution*: split out from *Conditions / boundaries* to enforce the moderator-vs-confounder spine named in the quality gate. Moderators change the *real* effect size; confounders change the *observed* estimate. Kept deliberately neutral - the confounders here can bias the estimate in *either* direction (Q19 biases toward null, i.e. against the claim's size).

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

- Pass 3 - I don't see dependencies, really, rather I think several questions will be answered as a matter of course. For example I would have difficulty answering 10 without also answering 6 and 8.
- 22 and 30 grab my attention. I'm curious to see machine learning applied to the dataset, to estimate feature importance. Do the data clearly point in another direction?
- Starring 31 feels very meta 😅

## Answer pass - Round 1

Cluster of 3-5 questions chosen *because they share an intent*, not because they're spread across categories. List which questions and why this cluster.

**Cluster:** Q5, Q14, Q18, Q22, Q30
**Why this cluster:** All five share one sub-intent - *attribution*: is the observed 35%/26% gap caused by fluoride, or by systematic differences in who lives in fluoridated vs. unfluoridated communities? This is the confounder half of the moderator/confounder spine, and it directly answers the operator's stated pull ("22 and 30 grab my attention ... feature importance ... do the data point another direction?"). Q14 is deliberately included alongside Q18 because SES sits on *both* sides of the spine (moderator and confounder at once) - that tension is the analytical centre of the cluster.

**Prune-honouring note (prune-as-prioritization, run 006 shape):** the operator is unfamiliar and supplied no inline constraints (Pass 2 empty, as predicted). Their prioritization gave two signals - the stars (Q5, 10, 14, 18, 29, 31) and a sharper prose pull toward attribution (Q22, Q30). I formed the cluster around the attribution center of gravity: it takes starred Q5/Q14/Q18 and the prose-flagged Q22/Q30. Starred Q10 (reach) and Q29 (diffusion-signature-over-time) share a *different* sub-intent (generalization/moderation) and are held for convergence and a possible round 2. Q31 (the meta self-check) is run as a discipline *through* the cluster rather than answered as content - see the neutrality audit at the end of convergence.

**Provenance first (run 002 discipline, answered before the cluster):** web-search returns a strong, consistent *lead* (to verify, never cite) that the paired figures 35% (primary dmft) and 26% (permanent DMFT) trace to the **2015 Cochrane review** (Iheozor-Ejiofor et al., CD010856). Critically for this cluster, that same source reportedly notes most included studies predate ~1975, are ecological in design, and few adjusted for SES - i.e., the provenance *itself* flags the attribution problem this cluster is about. If that lead holds, the seed's two numbers are a pooled synthesis dominated by old, confounding-prone studies, not a single clean cohort. Everything below is conditional on verifying that provenance.

### A5 - Causal or associational? (the frame that makes attribution a question)
The seed is phrased as a bare comparison ("children receiving X had fewer than children receiving Y"). Read *associationally*, it is close to unfalsifiable and nearly uninteresting - of course two non-randomized groups differ. It only does work under the *causal* reading (fluoride -> fewer caries), which is the reading the downstream adversarial purpose will lean on. So attribution is not a side-question; it is *the* question. The honest status of the seed: a causal claim carried by observational, largely ecological evidence. That means the 35%/26% are upper-bound-flavored estimates of a causal effect that any uncontrolled confounder could be inflating - or, symmetrically, that diffusion-toward-null (struck Q19) could be deflating. Which way the net bias runs is exactly what A18/A22/A30 try to bound.

### A14 - SES as a *moderator* (changes the real effect size)
Caries has a steep socioeconomic gradient: lower-SES children have more caries (more sugar exposure, less dental access, less preventive care). Mechanically, a *relative* reduction of 35% is taken off a baseline, and low-SES populations have a larger baseline - so the same relative percentage translates into a larger *absolute* number of teeth saved among disadvantaged children. Lead (verify): fluoridation is repeatedly described as *narrowing absolute SES inequality* in caries because it delivers most benefit where baseline risk is highest, while relative gradients persist. As a moderator, then, SES predicts the effect is **larger** (in absolute terms) in high-caries/low-access populations and **smaller** where baseline caries is already low (affluent, good dental access, fluoride from other routes). This is a genuine boundary condition, not a weakening trick: it says *where* the 35%/26% are conservative and where they are optimistic.

### A18 - SES as a *confounder* (changes the observed estimate)
The same variable cuts the other way on the observed number. Communities that fluoridate are not random draws; they can differ from non-fluoridating ones in income, dental-care access, diet, and health behavior. If fluoridating communities are systematically better-off, part of the raw gap is SES, not fluoride, and the true effect is **smaller** than 35%/26%. Lead (verify): both the York review (2000) and Cochrane (2015) reportedly single out *inadequate adjustment for SES* as a primary reason the evidence is graded low quality; most studies used area-level, not individual-level, SES controls, which under-adjust. So SES is simultaneously (A14) a reason the effect could be larger in absolute terms among the poor and (A18) a reason the *measured* contrast is partly spurious. **The spine's whole point is that these are not the same claim and must live in separate columns.** Same word, opposite sides of the map.

### A22 - Selection and migration (which direction does sorting bias run?)
Two named mechanisms, opposite signs:
- *Selection into fluoridated areas.* If dental-health-conscious families preferentially live in (or move to) fluoridated communities, they carry other caries-protective behaviors with them, and the raw gap over-credits fluoride. Bias: **inflates** the observed effect.
- *Migration / misclassification toward null.* Children move between communities; exposure is classified by current residence, not lifetime dose. Movers dilute the contrast between "fluoridated" and "unfluoridated" groups. Bias: **deflates** the observed effect (same direction as the struck-but-relevant diffusion/halo Q19).
Attribution therefore can't be settled by naming confounders alone - the net bias is a *sum of opposite-signed* mechanisms, and which dominates is an empirical question that ecological data mostly cannot answer. This is where the operator's "feature importance / do the data point another direction?" instinct meets its limit: the strongest observational designs still can't cleanly separate these without individual-level exposure data.

### A30 - The single strongest alternative explanation - and the design that defeats it
If forced to name *one* rival to "fluoride caused the gap," it is **residual SES confounding** (A18): fluoridating communities differ, adjustment was area-level and incomplete, so an unknown share of 35%/26% is composition, not causation. That is the adversarial lever the downstream purpose wants.
But neutrality (Q31) requires naming what *defeats* that rival, and it exists: **fluoridation-cessation natural experiments** (Calgary 2011, Juneau) hold the community roughly fixed and vary fluoride over *time*, which strips out cross-community SES sorting. Leads (verify) report caries rose after cessation - in Calgary relative to still-fluoridated Edmonton, and in Juneau via Medicaid caries-procedure claims - *even in the fluoride-toothpaste era*. A within-community time design is exactly the tool that residual-SES-confounding cannot easily explain away. So the strongest alternative explanation is real and load-bearing for the *old ecological* estimates, but the *best modern designs* point back toward a genuine (if smaller) causal effect. The attribution answer is therefore two-tiered: **confounding plausibly inflates the historical 35%/26%; cessation experiments suggest a real causal core remains, at reduced magnitude.**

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

The five answers do not stack additively; they pull against each other in ways that reshape the map:

- **A14 *symmetrizes* A18 [medium].** The clearest edge in the cluster. SES appears on *both* sides of the moderator/confounder spine: A14 makes it a reason the effect is *larger* (absolute benefit concentrates in high-baseline-risk poor children), A18 makes it a reason the *observed* effect is *smaller* (better-off communities fluoridate). Same variable, opposite ledger sides, jointly recasting "the SES condition" as inherently two-signed. This is the same *symmetrizes* move logged in runs 003/004, now appearing on a single *variable* rather than across a stakeholder cast - a new substrate for the edge.
- **A22 *symmetrizes* itself.** Unusually, the symmetry is *within* one answer: selection-in inflates, migration-out deflates. Worth flagging as a possible sub-type - symmetry internal to a single node, not across two nodes.
- **A30 *deflates then partially-restores* A18.** A30 first elevates residual SES confounding to "strongest alternative explanation" (making A18 central), then the cessation-experiment evidence *deflates* that same rival for the modern/causal question. A18 is not refuted; it is *scoped* - it owns the old ecological estimates but not the within-community time-series. This is close to *contextualizes* but sharper: A30 partitions A18's domain of validity rather than reframing what it is about.
- **A5 *constrains-the-decidability* [candidate] of the whole cluster.** Until the causal-vs-associational reading is fixed (A5), none of A14/A18/A22/A30 have a determinate target: confounding only "biases" an estimate if there is a causal parameter being estimated. A5 is upstream of the cluster's decidability, echoing the run-006 A3->seed instance. Second sighting of this candidate edge - worth promoting toward [medium] if it recurs.
- **A30 *operationalizes* [medium] the neutrality gate (Q31).** A30 converts "don't tilt toward weakening conditions" from an intention into a concrete test: *name the design that defeats your strongest confounder*. The cessation experiments are that test. This is what kept the map honest - the self-check became a monitorable step, not a vibe.

The through-line: attribution is not a single number-to-discount but a **partition** - historical ecological estimates (confounding-inflated, SES-dominated) vs. modern within-community estimates (smaller, more causally credible). The cluster's answers agree on the partition even while disagreeing on sign.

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

### Part 1 - The neutral condition-map (engine-task output)

This is the honest map: when do the 35%/26% reductions hold, grow, shrink, or become unmeasurable? Moderators (change the *real* effect) and confounders (change the *observed* estimate) are kept in separate columns per the quality gate. Direction of effect on the reported figures is marked ↑ (makes true/observed reduction larger), ↓ (smaller), or ↕ (either, depending).

| Condition | Type | Direction on 35%/26% | Basis (all leads, to verify) |
|---|---|---|---|
| High baseline caries risk / low-SES population | **Moderator** | ↑ absolute (relative ~stable) | Larger baseline -> same % is more teeth saved; fluoridation narrows absolute SES gap |
| Fluoride-toothpaste era / competing fluoride routes | **Moderator** | ↓ | Marginal benefit of *water* shrinks when fluoride arrives topically anyway (Cochrane caveat) |
| Low tap-water consumption (bottled/sugary drinks) | **Moderator** | ↓ | Dose actually delivered falls below the concentration on paper |
| Dentition: primary vs. permanent | **Moderator** | primary ↑ (35%) vs. permanent ↓ (26%) | Already split in the seed; exposure duration + time-at-risk differ |
| Residual SES confounding (better-off communities fluoridate) | **Confounder** | ↓ (observed > true) | York/Cochrane: area-level, incomplete SES adjustment inflates raw gap |
| Selection into fluoridated areas (health-conscious families) | **Confounder** | ↓ (observed > true) | Protective behaviors travel with the group, over-crediting fluoride |
| Diffusion / halo + migration misclassification | **Confounder** | ↑ (observed < true) | Fluoride reaches "controls"; movers dilute contrast -> true effect *larger* than measured |
| Ecological (community-level) design | **Confounder** | ↕ | Group averages may not equal individual effects; can bias either way |
| Historical/publication era of the study | **Confounder** | ↓ (observed > true) | Older, weaker studies dominate the pooled 35%/26% and tend to report larger effects |

**Reading the map:** SES appears twice, on purpose (A14/A18) - it is the one variable that is a moderator *and* a confounder, and collapsing the two readings is the single easiest way to make the map lie. The confounder column is not one-signed: residual SES and selection push the *observed* number above the truth, while diffusion+migration push it below. The net direction of bias in any given estimate is unknown without individual-level exposure data.

**Confidence: low-to-moderate.** Low because every cell rests on unverified web-search leads and the provenance (Cochrane CD010856) is itself flagged as low-quality evidence. Moderate, not lower, because the moderator/confounder *structure* is robust to the specific numbers - it would survive even if the 35%/26% were re-estimated. **What would raise confidence:** verifying the Cochrane provenance and its risk-of-bias table; finding individual-level (not ecological) studies with proper SES adjustment; and checking whether the cessation natural experiments (Calgary/Juneau) replicate with pre-registered analyses.

### Part 2 - Adversarial harvest (downstream purpose, kept separate)

*This is the operator's counter-case material, built from the attenuation/failure cells above. It is deliberately quarantined from the map so the reader sees the neutral map first.* The strongest reasoned case *against relying on the seed's 35%/26%* - not against fluoride per se - is:

1. **Provenance is weak at the root.** The paired figures trace (lead) to a synthesis Cochrane itself grades low-quality, dominated by pre-1975 ecological studies with incomplete SES control. The numbers are old-evidence artifacts presented as current fact.
2. **The number is era-stale.** In a fluoride-toothpaste world the *marginal* benefit of fluoridated water is smaller than 35%/26% (moderator: competing routes). Citing the historical figure overstates today's benefit.
3. **Residual confounding plausibly inflates it.** Better-off communities fluoridate and health-conscious families sort into them (A18/A22-selection); an unknown share of the gap is composition, not fluoride.
4. **Relative masks absolute.** A 35% relative reduction can be a fraction of a tooth in absolute terms (lead: ~0.29 fewer DMFT) - rhetorically large, clinically modest where baseline caries is already low.

**Seam made visible (intellectual honesty requirement):** this counter-case is *bounded*, and here is where it breaks. The cessation natural experiments (A30) vary fluoride within a fixed community and still show caries rising after removal, in the toothpaste era - which defeats the residual-SES-confounding argument (#3) for the modern causal question and blunts #2. So the adversarial harvest is strongest against *the specific 35%/26% figures as a current, precise, causal claim* and weakest against *the existence of a (smaller) causal effect*. An adversary who overreaches from "the numbers are shaky" to "fluoride does nothing" walks straight into the cessation evidence.

### Neutrality audit (Q31, run explicitly)

Did the adversarial downstream leak into the neutral map? Check: the confounder column includes diffusion+migration (↑, works *for* the claim's true size) and the map states SES-as-moderator makes the effect *larger* among the poor. The single most claim-favorable piece of evidence (cessation experiments) is given the last word in both the interactions and A30. That is the tell that the map was built engine-task-first, not harvest-first. **One honest wobble:** the cluster itself was selected around *attribution*, which is confounder-heavy terrain, partly because the operator's prune pulled there. That is legitimate prune-as-prioritization, not motivated conditionality - but it means the *moderator* half of the map (era, dose, consumption) is mapped more thinly than the confounder half and deserves a dedicated round before the counter-case is shipped. Flagged, not smuggled.

## Open questions / off-ramps
- **Round 2 (moderator-focused):** the starred-but-unclustered Q10 (reach/generalization) and Q29 (diffusion-signature-over-time), plus Q13/Q16, would fill the thin moderator half of the map. Natural next cluster.
- **Provenance verification is the highest-leverage single task:** confirm whether 35%/26% is Cochrane CD010856, and pull its risk-of-bias table. The whole map is conditional on it.
- **Gateway intents surfaced (offer, don't diverge):**
  - *Evaluative* - "how good is the underlying evidence?" is already knocking (the low-quality-provenance thread). A clean P2-style verdict-with-confidence is one hop away.
  - *Applicative* - "does water fluoridation still pay in a fluoride-toothpaste era, and for whom?" The moderator map (high baseline risk + low toothpaste use + low bottled-water use) is a targeting rule waiting to be built (Q32).
  - *Decision-oriented* - "should community X fluoridate?" - would consume this map plus a local-context layer.
- **Struck question re-entered:** Q26 (absolute vs. relative reduction) was struck in the prune but forced its way back through A14 and the harvest (#4). A finding in its own right - see process observations.

## Process observations vs. prior runs
- **Conditional/empirical as primary engine-task worked, and did not collapse to Evaluative.** The prediction in pre-flight held: divergence leaned on *Conditions/boundaries* and *Evidence/Provenance*, and the answer pass produced a **condition-map (with a moderator/confounder table)**, not a verdict-with-confidence. The Evaluative intent showed up only as a *gateway* at convergence, exactly where engine-notes predicts gateways appear. This is the first live demonstration of the Conditional/empirical engine-task.
- **The moderator/confounder spine did real work.** It was not decorative: SES landing on both columns (A14/A18) was the sharpest single insight of the run, and it only appears if you refuse to collapse the two. This validates the quality gate's first criterion as a *generative* constraint, not just a cleanup rule.
- **Evidence-role + Conditional produced a different shape than Evidence-role + Evaluative (run 008).** Where 008 (per its pre-flight lineage) pulled toward provenance/quality/reach as the *destination*, here provenance was a *prerequisite* answered first (run-002 discipline) and the destination was the condition-space. Same role lens, different engine-task, different center of gravity. Supports "role matters but its effect is intent-mediated."
- **Prune-as-prioritization (run 006) reproduced cleanly with an unfamiliar operator.** Pass 2 was empty (no inline constraints); the operator scoped the cluster via stars + a prose pull. New wrinkle: the two prioritization signals (stars vs. prose) *diverged slightly*, and the prose pull ("22 and 30 grab my attention") was the more reliable center. Finding: **when stars and prune-prose disagree, the prose names the true sub-intent; the stars are a wider net.**
- **A struck question re-entered through the cluster (Q26, absolute-vs-relative).** Pruning a question does not remove its content if the sub-intent pulls it back. Echoes engine-notes' "low-quality questions still pull the answer pass off-center," but here it was a *useful* struck question re-entering - the inverse failure mode. Worth a note: **the prune filters the question list, not the concept space.**
- **New meta-edge substrate:** *symmetrizes* appeared on a single *variable* (SES across the spine) and even *within a single node* (A22 selection-in vs. migration-out), not across a stakeholder cast as in runs 003/004. And *constrains-the-decidability* got its second sighting (A5 -> cluster). Both logged below.

### Updates to make in notes (done post-run)
- `seed-patterns.md`: add **P9 - Empirical effect-size claim, role=Evidence, engine-task=Conditional/empirical, downstream=Adversarial, unfamiliar operator**. Produces a moderator/confounder condition-map (mixed medium: prose + table) with a separately-quarantined adversarial harvest. Prune-as-prioritization. Structural neighbor P2; adversarial-downstream neighbor P5.
- `engine-notes.md`: (1) promote *constrains-the-decidability* toward [medium] pending one more sighting (now 2: run 006, run 009); (2) note the *symmetrizes-on-a-single-variable* and *symmetrizes-within-a-node* substrates; (3) new [candidate]: "when prune stars and prune-prose diverge, prose names the sub-intent"; (4) new [candidate]: "the prune filters the question list, not the concept space - struck questions re-enter through the cluster's sub-intent."

## What I'd do next
- **Verify the provenance** (is 35%/26% Cochrane CD010856, and what is its risk-of-bias table?). One task, highest leverage - the entire map hangs on it. Stop there; everything else is a follow-on round.
