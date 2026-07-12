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

## Answer pass - Round 2 (moderator cluster)

**Cluster:** Q10, Q12, Q13, Q15, Q16
**Why this cluster:** Round 1 was confounder-heavy (does the observed gap reflect fluoride or composition?). Round 2 takes the complementary sub-intent - *moderation*: given a real effect, what conditions set its *size*, and where does it therefore transfer? All five share that intent. Q10 (reach) is included because the moderators *are* the reasons the number does or doesn't generalize - reach is the moderator set evaluated at a different point in condition-space.

**Neutrality note carried forward (Q31):** the moderators surfaced here mostly point *downward* (era, consumption shift), which favors the adversarial downstream. To keep the map honest I deliberately answer where the effect is *robust or larger* too (A13's cessation floor, A16's high-consumption populations, and the Q32 targeting rule), and I flag the one place round 2 *helps* the claim against a naive adversary (the era/diffusion aliasing in the interactions).

### A13 - Era / co-intervention (the dominant modern moderator)
The largest single moderator. When fluoride reaches teeth by other routes - toothpaste (near-universal since ~1975), rinses, professional topical application, fluoridated-water-processed foods/drinks - the *marginal* benefit of the *water* channel shrinks, because much of the protective effect is already delivered. So the historical 35%/26% overstates today's *marginal* water effect. Lead (verify): Cochrane itself reportedly flags that most included studies predate widespread toothpaste, and that the modern effect is smaller (especially for permanent teeth). **But it does not go to zero:** the cessation natural experiments (round 1, A30) show caries rising after removal *in the toothpaste era*. So the era moderator has a *floor*, not a vanishing point - it attenuates the effect, it doesn't erase it.

### A12 - Dose-response is a ceiling with a competing harm, not a knob
The concentration→benefit relationship is non-linear (leads, verify): caries reduction rises from ~0 up to ~1.0 mg/L, then *plateaus* - above ~1.0-1.2 mg/L little additional benefit. Meanwhile dental fluorosis rises monotonically with dose. The US "optimal" of 0.7 mg/L (post-2015) is explicitly a *trade-off point*: near-plateau benefit while holding fluorosis low. Two consequences for the map: (1) you cannot buy a bigger effect by raising concentration - the benefit is already near-ceiling at optimal; (2) modern optimal (0.7) is *deliberately below* the historical range (up to 1.2) that generated some of the old figures, so a small slice of the historical-vs-modern effect difference is a *chosen* dose reduction, not just co-intervention. The lever is delivering the optimal dose to those *not otherwise reached*, not turning the dial up.

### A16 - Delivered dose ≠ concentration on paper (a moderator that has grown over time)
The effect depends on fluoride actually ingested/contacting teeth, which consumption behavior modulates: children who drink mostly bottled water (typically little/no fluoride), sugary drinks, or filtered water get less of the labeled concentration; those who drink lots of tap water get more. Infant formula reconstituted with fluoridated water raises early systemic exposure (lead: lowers caries, small fluorosis risk). Critically, this moderator is *not static* - bottled-water consumption has risen over the decades, so the *delivered-dose* contrast between "fluoridated" and "unfluoridated" communities has narrowed over time independent of the toothpaste story. Behavior sits between the policy (concentration) and the outcome (caries), and it has drifted.

### A15 - The primary-vs-permanent gap (35% > 26%): mechanism is under-determined
The seed's own two numbers encode a moderator (dentition), and the gap wants explaining. Two candidate mechanisms:
- *Exposure-duration / time-at-risk (the defensible reading):* primary teeth get early, consistent fluoride across their entire high-risk window; permanent teeth in a *child* sample have been erupted for fewer years and increasingly face non-fluoride risks (changing diet, less parental supervision) as the child ages. The measurement window is simply more favorable for primary teeth.
- *Systemic incorporation during development (the search's story - treat skeptically):* one lead attributes the larger primary-teeth effect to systemic fluoride uptake during post-birth tooth formation. **This conflicts with the modern consensus that fluoride acts mainly topically/post-eruption** (round 1's struck Q27). I flag the conflict rather than adopt the systemic explanation; the exposure-duration reading does not require the contested systemic mechanism and should be preferred until verified.
Either way, the 35/26 split is a *real* moderator contrast, but its *cause* is not decidable from the numbers alone.

### A10 - Reach: the moderators are the transfer function
Does a number from one context transfer to another? Only insofar as the moderators match. The historical 35%/26% came (lead) from populations that were largely pre-toothpaste (A13), higher-concentration (A12), higher-tap-consumption / low-bottled-water (A16), and often higher-baseline-caries (round 1, A14). A modern, affluent, low-baseline, high-topical-fluoride, high-bottled-water community differs on *every* moderator - so the historical figure should be expected to *over*-predict its benefit. Conversely, a low-income community today with high sugar intake, little dental access, and low fluoride-toothpaste use matches the old moderator profile better and should still see a material effect. **Reach is not a property of the number; it is the moderator set re-evaluated at the destination.**

### Interactions between answers - Round 2

- **A10 *makes-central* the whole moderator set.** Reach turns out not to be a separate question but the integral of A12/A13/A15/A16 evaluated at a new point. This promotes the moderator map from "list of caveats" to "transfer function."
- **A13 and A16 *compound and entangle*.** Both push the modern effect down (topical fluoride universal; bottled water up) and both track the same decades, so they are historically correlated and hard to separate - the round-2 analogue of round 1's SES-on-both-sides, but across *two* moderators rather than one variable's two roles.
- **A12 *reframes* "more fluoride = more benefit" as false above the plateau.** The policy lever is *coverage of the unreached at optimal dose*, not concentration - which feeds the Q32 targeting rule directly.
- **A15 *constrains-the-decidability* of the seed's own 35/26 split.** Without fixing systemic-vs-topical mechanism and the measurement window, the *cause* of the gap can't be settled from the data at hand. Third sighting of this edge in the run (with A5→cluster and round 1's uses) - it is doing a lot of work here.
- **Cross-round, the sharpest finding: the era moderator (A13) *aliases* the diffusion/migration confounder (round 1, Q19/A22).** Both produce the *same observable signature* - a measured effect that *declines over time* - but for different reasons: A13 is a *real* attenuation of the true effect; diffusion is *control-group contamination* that shrinks the *observed* gap while the true effect is unchanged (or larger). From the time-series alone you *cannot tell which is which*. This is not *symmetrizes* (opposite ledger sides) and not plain *constrains-the-decidability* (single node's truth value); it is two *different* nodes - one moderator, one confounder - producing one indistinguishable signal. Proposing a new candidate edge: ***aliases*** - two nodes yield the same observable, so the current data cannot separate them; a new design is required (exactly the individual-level-exposure ask in Q23). See process observations.

## Answer pass - Round 3 (de-aliasing / identification)

**Cluster:** Q23, Q24 (the two Evidence questions), read as one sub-intent: *identification* - what design breaks the era↔diffusion alias, and what survives even the best design? This round is methodology, not substance: it does not add condition-map rows, it asks which rows the data can actually *tell apart*. It is the direct follow-on the aliasing edge demanded.

**Neutrality note (Q31):** this round mostly *strengthens* the causal case (the best de-aliasing design, cessation, points positive). I flag that up front rather than bury it - a de-aliasing round that only produced adversarial ammunition would be the tell of motivated conditionality. It didn't.

### A23 - Individual-level fluoride biomarkers: measure the contamination instead of inferring it
The alias exists because exposure is classified by *residence* (fluoridated community vs. not), which is a proxy for *delivered dose*. Biomarkers (leads, verify: urinary fluoride ~24-48h recent intake; fingernail/toenail ~weeks-months cumulative) replace the proxy with a measurement. What that de-aliases:
- **Diffusion becomes observed, not assumed.** If "unfluoridated" controls show elevated nail-fluoride, the halo is *measured* - you can quantify how contaminated the control group is instead of speculating. The confounder moves from latent to data.
- **The dose-response can be estimated at the individual level** (A12's curve), so "less fluoride actually reaching teeth" (era/delivered-dose moderator, A16) is separable from "controls got more than their address implies" (diffusion confounder).

But biomarkers introduce their **own new alias**: urinary/nail fluoride reflects *total* intake from *all* sources - water, swallowed toothpaste, tea, processed food. A biomarker de-aliases era-vs-diffusion but cannot by itself attribute the fluoride to the *water channel* specifically. So it trades a residence-vs-dose alias for a source-attribution alias. Closing that second alias needs the biomarker *plus* a detailed intake diary (water source/volume, toothpaste-swallowing, dietary halo) - which the leads list as the standard protocol precisely because no single measurement carries the identification alone.

### A24 - Cessation/reintroduction with difference-in-differences: dissolves the alias rather than solving it
The strongest available lever (leads: Calgary ceased 2011 vs. still-fluoridated Edmonton control; Juneau 2007; analyzed difference-in-differences on schoolchildren). Its identification logic is different in kind from biomarkers:
- It holds the *community roughly fixed* and varies fluoride in *time*, so cross-community SES/selection confounding (round 1, A18/A22) largely differences out - the thing a cross-sectional ecological study cannot do.
- The still-fluoridated control absorbs the *secular trend* (background caries change from diet, sealants, toothpaste), so a DiD estimand nets it out.

The subtle point for *our* alias: cessation doesn't *decompose* the historical time-trend into "real attenuation" vs. "diffusion." It **sidesteps the need to** by producing a *direct contemporary estimate* of the water effect. You no longer have to ask "how much of the 1950-2015 decline in the measured effect was era vs. halo?" - you measure today's effect head-on. That is a **"decide one level up" move** (engine-notes candidate): rather than solve the decomposition, re-parameterize to the quantity you actually care about (the modern marginal effect) and estimate *that*. I'm naming this as its own relationship: cessation ***dissolves*** the alias (removes the need to decide) rather than ***de-aliasing*** it (deciding between the two). See interactions.

### Interactions between answers - Round 3, and the residual that survives

- **A23 and A24 attack *different* aliases and are complementary, not redundant.** Biomarkers de-alias *era-vs-diffusion* (mechanism decomposition) but leave *source attribution* open. Cessation dissolves *era-vs-diffusion* (by re-parameterizing to the modern effect) but leaves *diffusion-in-the-level* open (see residual). Neither alone is complete; the leads' "biomarker + diary + geocode" protocol plus a cessation design is the belt-and-braces identification.
- **The residual alias that even cessation cannot kill.** A cessation DiD still estimates a *contrast* between the ceased community and a still-fluoridated (or now-lower-fluoride) reference. If diffusion/halo contaminates the reference, the *modern* estimate is itself diluted toward null - i.e., cessation gives an honest *lower bound* on the contemporary effect, not a point estimate. So diffusion re-enters, not as "did the effect decline?" but as "is even today's directly-measured effect an underestimate?" **The alias is not eliminated; it is pushed from the *trend* to the *level*.** This is the deepest finding of the round: de-aliasing designs relocate the identification problem rather than closing it, and the honest output is a *bounded* effect (attenuated-but-real, with a floor set by cessation and a possible upward correction for residual halo).
- ***dissolves* vs *aliases* vs *constrains-the-decidability* - a small family.** Round 1/2 gave *aliases* (two nodes, one signal, data can't separate). Round 3 adds *dissolves* (an answer that removes the *need* to separate by re-parameterizing to a directly-measurable quantity). And *constrains-the-decidability* (a node that can't be decided without slot-filling) is the third member. All three are about *decidability*, not meaning or weight - they may be one edge-family with three operations: *block* (constrains), *confuse* (aliases), *bypass* (dissolves). Flagging the family for engine-notes; watching whether the trio recurs together.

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

This is the honest map: when do the 35%/26% reductions hold, grow, shrink, or become unmeasurable? Moderators (change the *real* effect) and confounders (change the *observed* estimate) are kept in separate columns per the quality gate. Direction of effect on the reported figures is marked ↑ (makes true/observed reduction larger), ↓ (smaller), or ↕ (either, depending). Rows deepened by round 2 are marked (R2).

| Condition | Type | Direction on 35%/26% | Basis (all leads, to verify) |
|---|---|---|---|
| High baseline caries risk / low-SES population | **Moderator** | ↑ absolute (relative ~stable) | Larger baseline -> same % is more teeth saved; fluoridation narrows absolute SES gap |
| Fluoride-toothpaste era / competing fluoride routes (R2) | **Moderator** | ↓ to a *floor*, not zero | Marginal water benefit shrinks when fluoride arrives topically; cessation studies show it doesn't vanish |
| Fluoride concentration / dose (R2) | **Moderator** | ↑ up to ~1.0 mg/L, then **plateau** | Non-linear; benefit near-ceiling at optimal; can't buy more effect by raising dose; fluorosis rises monotonically |
| Delivered dose vs. label: tap vs. bottled/sugary drinks (R2) | **Moderator** | ↓ (and *growing* over time) | Bottled-water rise narrows the real fluoridated-vs-not contrast independent of toothpaste |
| Dentition: primary vs. permanent (R2) | **Moderator** | primary ↑ (35%) vs. permanent ↓ (26%) | Exposure-duration/time-at-risk reading preferred; systemic-mechanism reading conflicts with topical consensus - flagged |
| Reach / generalization (R2) | **Moderator (synthesis)** | ↕ = moderators at the destination | Historical figure over-predicts modern affluent low-baseline settings; under-predicts low-access high-sugar ones |
| Residual SES confounding (better-off communities fluoridate) | **Confounder** | ↓ (observed > true) | York/Cochrane: area-level, incomplete SES adjustment inflates raw gap |
| Selection into fluoridated areas (health-conscious families) | **Confounder** | ↓ (observed > true) | Protective behaviors travel with the group, over-crediting fluoride |
| Diffusion / halo + migration misclassification | **Confounder** | ↑ (observed < true) | Fluoride reaches "controls"; movers dilute contrast -> true effect *larger* than measured |
| Ecological (community-level) design | **Confounder** | ↕ | Group averages may not equal individual effects; can bias either way |
| Historical/publication era of the study | **Confounder** | ↓ (observed > true) | Older, weaker studies dominate the pooled 35%/26% and tend to report larger effects |

**Reading the map (now populated on both halves).** SES appears twice on purpose (A14/A18) - a moderator *and* a confounder; collapsing them is the easiest way to make the map lie. Two entanglements limit what the data can decide: (1) **era ↔ delivered-dose** (A13/A16) both push the modern effect down along the same timeline and are hard to separate; (2) **era-moderator ↔ diffusion-confounder** *alias* each other - both make the *measured* effect decline over time, one because the true effect shrank, the other because the control group got contaminated, and the time-series alone cannot tell them apart. The confounder column is not one-signed: residual SES and selection push observed *above* true; diffusion+migration push it *below*.

**Confidence: low-to-moderate.** Low because every cell rests on unverified web-search leads and the provenance (Cochrane CD010856) is itself graded low-quality. Moderate, not lower, because the moderator/confounder *structure* - and especially the two entanglements - is robust to the specific numbers; it would survive a re-estimation. **Round 3 (de-aliasing) sharpens this into a shape, not just a level:** the honest estimand is a *bounded* effect - cessation difference-in-differences studies (Calgary/Edmonton, Juneau) set a *floor* (a real, contemporary, causal effect that survives the toothpaste era), while residual diffusion/halo in the reference group means even that floor may *understate* today's effect. The historical 35%/26% sits *above* this modern band (pre-toothpaste, higher dose, higher tap consumption). So: attenuated-but-real, with the historical figure as a high-water mark and cessation as the floor. **What would raise confidence:** verifying the Cochrane provenance and its risk-of-bias table; individual-level *fluoride-biomarker* studies (urine/nail) paired with intake diaries and geocoding, which move diffusion from inferred to measured (A23); and pre-registered replications of the cessation experiments (A24). Note the ceiling on *any* observational identification: A23 shows biomarkers trade the residence-vs-dose alias for a source-attribution alias, and A24 shows cessation relocates diffusion from the trend to the level - so even the best designs bound the effect rather than point-identify it.

### Part 2 - Adversarial harvest (downstream purpose, kept separate)

*This is the operator's counter-case material, built from the attenuation/failure cells above. It is deliberately quarantined from the map so the reader sees the neutral map first.* The strongest reasoned case *against relying on the seed's 35%/26%* - not against fluoride per se - is:

1. **Provenance is weak at the root.** The paired figures trace (lead) to a synthesis Cochrane itself grades low-quality, dominated by pre-1975 ecological studies with incomplete SES control. The numbers are old-evidence artifacts presented as current fact.
2. **The number is era-stale.** In a fluoride-toothpaste world the *marginal* benefit of fluoridated water is smaller than 35%/26% (moderator A13: competing routes; plus A16: bottled-water rise narrows the delivered-dose contrast; plus A12: modern optimal 0.7 mg/L is a deliberate step down from the historical range). Citing the historical figure overstates today's marginal benefit.
3. **Residual confounding plausibly inflates it.** Better-off communities fluoridate and health-conscious families sort into them (A18/A22-selection); an unknown share of the gap is composition, not fluoride.
4. **Relative masks absolute.** A 35% relative reduction can be a fraction of a tooth in absolute terms (lead: ~0.29 fewer DMFT) - rhetorically large, clinically modest where baseline caries is already low.

**Seam made visible (intellectual honesty requirement):** this counter-case is *bounded*, and here is where it breaks - rounds 2 and 3 sharpened the breaks.
- The cessation natural experiments (A30/A24) vary fluoride within a fixed community and still show caries rising after removal, in the toothpaste era - defeating the residual-SES-confounding argument (#3) for the modern causal question and putting a *floor* under #2 (A13: attenuates, doesn't vanish).
- **Round 2's aliasing result weakens a tempting version of #2.** An adversary will want to argue "the measured effect declined over time, therefore fluoridation stopped working." But the era moderator (real attenuation) and the diffusion confounder (control-group contamination) *alias* each other - the same declining-over-time signature is produced by both, and one of them (diffusion) means the *true* effect didn't shrink. "The number went down over time" does **not** license "the effect went down."
- **Round 3 closes that exit entirely.** The de-aliasing analysis shows the *right* response to the aliasing is not to pick a side but to measure the modern effect directly (cessation) - and when you do, it's positive. Worse for the adversary: residual halo means the direct modern estimate is a *lower bound*, so the true contemporary effect is at least what cessation shows and plausibly more. The time-trend argument is not just under-identified (round 2); it is *superseded* by a direct estimate that points the other way (round 3).
So the harvest is strongest against *the specific 35%/26% as a current, precise, causal claim* and weakest against *the existence of a (smaller) causal effect*. The defensible adversarial position after three rounds is narrow: **"the headline 35%/26% is a pre-toothpaste, higher-dose, confounding-inflated high-water mark that overstates the marginal benefit of adding fluoridation to a modern low-risk community with universal toothpaste"** - true, useful, and materially weaker than "fluoride doesn't work." The one *pro-identification* concession the adversary can bank: even the best designs only *bound* the effect (A23/A24), so precise modern point estimates should be distrusted in both directions.

**Claim-positive counterweight (Q32 targeting rule).** The moderator map is not only an attenuation story; run in the *positive* direction it predicts where the effect is still material today: **low fluoride-toothpaste use + high baseline caries / low dental access + high tap-water (low bottled-water) consumption**. That is a usable targeting rule and the honest other half of the harvest - the conditions under which the seed's claim, suitably shrunk, still holds. Round 3 adds that in exactly those populations the cessation-floor logic bites hardest (most to lose from removal), so the targeting rule is where the causal case is *strongest*, not merely where the attenuation is smallest.

### Neutrality audit (Q31, run explicitly, updated after round 3)

Did the adversarial downstream leak into the neutral map? Checks that say no: the confounder column includes diffusion+migration (↑, works *for* the claim's true size); SES-as-moderator makes the effect *larger* among the poor; the cessation experiments get the last word; round 2's aliasing finding *disarms* a naive adversarial reading of the time trend; and **round 3 - which the operator requested - ended up strengthening the causal case, and the run says so plainly rather than soft-pedaling it.** A harvest-first run would not have volunteered that the de-aliasing round cuts against the downstream purpose. That is the strongest single piece of evidence across all three rounds that the engine-task stayed neutral.

**Round 1's honest wobble is resolved (round 2) and stress-tested (round 3).** The moderator half is populated; the two entanglements (SES double-life; era↔diffusion aliasing) are mapped; and the identification round shows what the data can and cannot decide. No motivated-conditionality leakage detected across three rounds. The one residual asymmetry (named modern moderators mostly attenuate) is *substantive*, not selection - and round 3 shows the attenuation has a measured floor, which is the opposite of an adversarial thumb on the scale.

## Open questions / off-ramps
- **De-aliasing round (from R2)** ✅ **Done (round 3).** Result: biomarkers de-alias era-vs-diffusion but open a source-attribution alias; cessation DiD *dissolves* the alias by re-parameterizing to a direct modern estimate; a *residual* alias survives (diffusion in the reference dilutes even the modern estimate, so it's a lower bound). Net: the honest estimand is a *bounded* effect, not a point.
- **Highest-leverage remaining task: provenance verification.** Confirm whether 35%/26% is Cochrane CD010856 and pull its risk-of-bias table. The whole map is still conditional on it.
- **New open question (from R3): can the effect ever be point-identified observationally, or only bounded?** Round 3 suggests every available design bounds rather than point-identifies. A future run could ask whether a stepped-wedge reintroduction (staggered rollout) tightens the bound, and how much precision is worth chasing given the effect is small and the decision (fluoridate or not) is coarse.
- **Gateway intents surfaced (offer, don't diverge):**
  - *Evaluative* - "how good is the underlying evidence?" is already knocking (the low-quality-provenance thread + round 3's identification-ceiling result). A clean P2-style verdict-with-confidence is one hop away.
  - *Applicative* - "does water fluoridation still pay in a fluoride-toothpaste era, and for whom?" Round 2 built most of the answer: the Q32 targeting rule is an Applicative output waiting to be lifted out, and round 3 says it's where the causal case is strongest.
  - *Decision-oriented* - "should community X fluoridate?" - would consume this map plus a local-context layer; round 3's bounded-effect framing is exactly the input a decision under uncertainty wants.
- **Struck questions re-entered - now four times.** Q26 (absolute/relative, R1), Q12 and Q15 (dose, dentition, R2), and in R3 the struck **Q19 (diffusion/halo)** and **Q24-adjacent** material became load-bearing: Q19 was struck in the prune yet is half of the aliasing edge and the residual-alias finding. Strengthens "the prune filters the list, not the concept space."

## Process observations vs. prior runs
- **Conditional/empirical as primary engine-task worked, and did not collapse to Evaluative.** The prediction in pre-flight held: divergence leaned on *Conditions/boundaries* and *Evidence/Provenance*, and the answer pass produced a **condition-map (with a moderator/confounder table)**, not a verdict-with-confidence. The Evaluative intent showed up only as a *gateway* at convergence, exactly where engine-notes predicts gateways appear. This is the first live demonstration of the Conditional/empirical engine-task.
- **The moderator/confounder spine did real work, and it is *generative twice over*.** Not decorative: it produced *two* entanglements that are the run's deepest findings - SES-on-both-sides (A14/A18, round 1) and the era↔diffusion *aliasing* (round 2). Both only appear if you refuse to collapse the columns. This is strong evidence the quality gate's first criterion is a generative constraint, not cleanup.
- **Two answer passes, split by sub-intent, beat one wide pass - and round 3 made it three.** Round 1 = attribution (confounders), round 2 = moderation (moderators), round 3 = identification (which of the above the data can tell apart). Each pass sharpened the previous and surfaced a *cross-round* edge - round 2's era↔diffusion *aliasing*, round 3's *dissolves* and the bounded-estimand result - that a single blurred pass would miss. Supports "cluster by intent" at the level of *rounds*: attribution → moderation → identification is a reusable spine for empirical effect-size seeds.
- **Evidence-role + Conditional produced a different shape than Evidence-role + Evaluative (run 008).** Where 008 (per its pre-flight lineage) pulled toward provenance/quality/reach as the *destination*, here provenance was a *prerequisite* answered first (run-002 discipline) and the destination was the condition-space. Same role lens, different engine-task, different center of gravity. Supports "role matters but its effect is intent-mediated."
- **Prune-as-prioritization (run 006) reproduced cleanly with an unfamiliar operator.** Pass 2 was empty (no inline constraints); the operator scoped the cluster via stars + a prose pull. New wrinkle: the two prioritization signals (stars vs. prose) *diverged slightly*, and the prose pull ("22 and 30 grab my attention") was the more reliable center. Finding: **when stars and prune-prose disagree, the prose names the true sub-intent; the stars are a wider net.**
- **A struck question re-entered through the cluster - three times now (Q26, Q12, Q15).** Pruning a question does not remove its content if the sub-intent pulls it back. Echoes engine-notes' "low-quality questions still pull the answer pass off-center," but here it was *useful* struck questions re-entering - the inverse failure mode. Confirmed across both rounds: **the prune filters the question list, not the concept space.**
- **New candidate meta-edge: *aliases*.** Two *different* nodes (one moderator, one confounder) produce the *same observable signature*, so the current data cannot separate them; a new design is required. Distinct from *symmetrizes* (opposite ledger sides of one move) and from *constrains-the-decidability* (one node's own truth value). First sighting: era-attenuation ↔ diffusion-contamination, both yielding "measured effect declines over time" (round 2). Ties directly to the diverge set's empirical questions (Q23/Q24 ask exactly how to de-alias). Watch for a second sighting before promoting past [candidate].
- **A third decidability edge, *dissolves* (round 3), and a possible edge-family.** Round 3's A24 (cessation) doesn't *decide* between the two aliased nodes; it removes the *need* to decide by re-parameterizing to a directly-measurable quantity (the modern effect), then estimating that. Naming this *dissolves*. It sits alongside *aliases* and *constrains-the-decidability* as three operations on *decidability* rather than meaning/weight: **block** (constrains - can't decide without slot-filling), **confuse** (aliases - two nodes, one signal), **bypass** (dissolves - re-parameterize so the decision is unnecessary). Proposing these as a candidate *edge-family* ("decidability edges") in engine-notes, separate from the meaning-change edges. *dissolves* also instantiates the standing "decide one level up" candidate - cessation decides the level we care about (modern effect) instead of the level we were stuck on (decompose the historical trend).
- **Identification rounds relocate rather than close the problem [candidate].** The deepest round-3 finding: each de-aliasing design *moves* the identification gap instead of eliminating it - biomarkers trade residence-vs-dose for source-attribution; cessation trades trend-diffusion for level-diffusion. The honest output of a de-aliasing round is therefore a *bounded* estimand plus an explicit statement of *where the residual gap now lives*, not a point estimate. Possibly general to empirical-seed runs that hit an aliasing edge.
- **Meta-edge substrates broadened:** *symmetrizes* appeared on a single *variable* (SES across the spine) and *within a single node* (A22 selection-in vs. migration-out), not across a stakeholder cast as in runs 003/004. *constrains-the-decidability* got a second, third *and* (via the family framing) reinforced sighting (A5→cluster; A15→seed's 35/26 split), enough to promote to [medium].

### Updates to make in notes (done post-run)
- `seed-patterns.md`: **P9** added - Empirical effect-size claim, role=Evidence, engine-task=Conditional/empirical, downstream=Adversarial, unfamiliar operator. Produces a moderator/confounder condition-map (mixed medium: prose + table) with a separately-quarantined adversarial harvest. Prune-as-prioritization. **Three answer passes split by sub-intent** (attribution → moderation → identification) each sharpened the last and surfaced cross-round edges. Structural neighbor P2; adversarial-downstream neighbor P5.
- `engine-notes.md`: (1) *constrains-the-decidability* → [medium] (3 sightings: run 006; run 009 A5, A15); (2) *symmetrizes* single-variable and within-node substrates; (3) new candidate edge ***aliases*** (run 009 R2); (4) new candidate edge ***dissolves*** + proposed **decidability-edge family** (block/confuse/bypass) (run 009 R3); (5) *dissolves* as a fresh instance of the "decide one level up" candidate; (6) new [candidate]: "identification rounds relocate rather than close the gap; output a bounded estimand + where the residual gap now lives"; (7) "when prune stars and prune-prose diverge, prose names the sub-intent"; (8) "the prune filters the question list, not the concept space" (four instances this run); (9) "cluster by sub-intent at the *round* level - attribution → moderation → identification, watching cross-round edges."

## What I'd do next
- **Verify the provenance** (is 35%/26% Cochrane CD010856, and what is its risk-of-bias table?). One task, still the highest leverage - the entire map hangs on it, and after three rounds the analysis is deep enough that the only thing gating a shippable output is confirming the source numbers are what we think. Stop there; the Applicative lift (Q32 targeting rule) and a P2-style Evaluative verdict are the two obvious follow-on runs, both now well-supplied by this run's three passes.
