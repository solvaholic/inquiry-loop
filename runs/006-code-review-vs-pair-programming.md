# Run 006 - "code-review-vs-pair-programming"

- **Date:** 2026-05-26
- **Operator:** @solvaholic
- **Engine:** Claude Opus 4.7 (via GitHub Copilot CLI)

## Seed
- **Statement:** Code review is more valuable than pair programming.
- **Initial role:** Assumption
- **Intent:** Decision-oriented - decide whether this assumption is warranted enough to act on (e.g., to default to code review over pair programming in a team's practice), with confidence and risk assessment, and a sketch of how to confirm or disconfirm.
- **Why this seed:** This is **P7-variant** in `notes/seed-patterns.md` - same shape as run 005, but on an assumption the operator does **not** hold strongly and has not deeply internalized. The point is to test whether run 005's prune-as-analytical-center pattern was a *role effect* (Assumption + Decision-oriented mechanically produces it) or an *operator-expertise effect* (an experienced operator on familiar territory produces the shape; the role/intent just makes it convenient).

  Operator stance: has encountered both practices, has opinions about each in different contexts, but does not hold "code review > pair programming" as a working belief. Will not be able to discharge self-checks inline the way run 005 could. If the answer pass carries the analytical weight here (and the prune does not), that's evidence the run 005 pattern was operator-expertise-bound. If the prune still carries it, that's evidence the pattern is role-bound and generalizes.

## Pre-flight notes (from engine)

*[Engine to complete at run time. Suggested anchors:]*

### Engine-notes beliefs I'm leaning on
- **"Initial role still matters [medium]"** with the run-005 update: role=Assumption's biggest effect in run 005 was on *where* the work happened (the prune), not on which categories swelled. **This run is the direct test of whether that's a role effect or an operator-expertise effect.** Engine should *not* assume the prune will carry the analytical weight; that assumption is what's being tested.
- **"Prune can be the analytical center of the loop [medium]"** has an explicit operator-expertise caveat. Pre-flight should *predict* whether this run reproduces the pattern - and, importantly, predict what the answer pass looks like *if it doesn't*. (Likely: the answer pass does more independent work; the verdict is more tentative because the operator can't supply ground-truth constraints from experience.)
- **"Cluster by intent, not category [high]"** still applies - the cluster should be decision-oriented, drawing from *Conditions/boundaries*, *Evidence*, *Decision-stakes*, *Test-the-assumption*.
- **"Web-search output is a lead, not a citation [high]"** - the empirical literature on code review and pair programming is *substantial* and well-cited. This run can lean on it more than run 005 could (which leaned on operator domain expertise). Treat results as leads; verify before quoting.
- **"Constraints from prior runs are domain-specific" [medium]"** - run 005's substantive findings (preconditions-not-outputs as monitoring surface, the indirect-leverage analysis) do *not* transfer here. The *structural* lessons (Decision-stakes as a category, P7's output shape) may. Verify before applying.

### P7 / P7-variant predictions I'm treating as hypotheses to confirm or break

The key fork:

| If P7's strengths are a *role effect* | If P7's strengths are an *operator-expertise effect* |
| --- | --- |
| Prune still carries substantial analytical work even when the operator doesn't hold the assumption | Prune is much shallower; answer pass does most of the work |
| Output still takes the precondition-monitoring shape | Output may drift toward P2-style verdict (because empirical literature is available) or toward genuine uncertainty (no resolution possible) |
| Less-familiar operator can still apply P7 usefully on assumptions they encounter | P7 is bounded to experienced operators; we need a different pattern for less-familiar operators |

I should not pre-decide which fork is right. Watch the prune ratio, the prune note depth, and whether the operator's prune notes *answer* questions or *defer* them.

### My category-shape predictions for P7-variant (check at end)

Predictions relative to run 005's role=Assumption baseline:

| Category | Predicted shift | Why |
| --- | --- | --- |
| *Test-the-assumption* | **swell** | Same role as 005; self-checks invited by Assumption-role. Unlike 005, these may *not* be discharged in the prune - operator can't dispatch from experience. |
| *Evidence* | **swell strongly** | Decision-oriented + operator lacks direct ground truth → external evidence becomes essential. This is the biggest predicted shift from 005. |
| *Conditions / boundaries* | **swell** | Different teams, codebases, and contexts make "more valuable" highly conditional. Whether code review beats pair programming probably depends heavily on team, codebase, work type. |
| *Decision-stakes* (carried from 005) | **moderate-to-swell** | Cost of being wrong matters; comparison set matters (it's not just review-vs-pair, it's review-vs-pair-vs-both-vs-neither-vs-mob-programming-vs-...). |
| *Probe the terms* | **swell** | "More valuable" - to whom, on what timescale, measured how? "Code review" - sync? async? formal? lightweight? Same ambiguity for pair programming. |
| *Follows-from* | **shrink** | Same reason as 005. |
| *Competing claims* | **moderate** | "Both are valuable in different contexts" is the obvious competing claim; *something else dominates both* is the interesting one. |
| *Generative* | **shrink** | Not Applicative; decision-oriented. |

### Pre-flight predictions about the run itself

Concrete, falsifiable predictions I'm committing to so we can check them at the end:

- **Prune ratio:** **35-45% kept** (vs. 005's 53%, vs. 003-004's ~47%). Mechanism: operator can't dispatch self-checks inline (no ground truth from holding the assumption), so more questions either survive to the answer pass or get deferred rather than answered-by-prune-note.
- **Prune-note style:** **deferrals and reframes will outnumber answers** (inverse of 005, where the operator's prune-notes mostly *answered* questions or installed constraints). If instead operator notes look like 005's - dispatching questions inline with constraint-style answers - that's strong evidence the run 005 pattern is role-bound, not expertise-bound. If they're mostly deferrals and clarifications, the pattern is expertise-bound.
- **Answer-pass weight:** **heavier than 005**. Predict 4-5 answers, each ~25-50% longer than 005's, because the engine must do more independent synthesis. Expect substantive web-search lifting, not just gloss.
- **Output shape:** **60% probability verdict-with-confidence-and-conditions (P2-like with caveats)**, **30% precondition-monitoring (genuine P7)**, **10% honest non-resolution** ("the comparison isn't well-formed; here's what is"). The seed has loaded enough terms that I expect the answer pass to dissolve the comparison rather than settle it - which would land closer to non-resolution than to either standard shape. **Failure mode to flag explicitly: fake-P7** - naming "preconditions" that don't function as monitorable tripwires for *this* assumption. P7's preconditions in 005 were monitorable because they were properties of the operator's actual situation (access, reachability, persuadability); a fake-P7 here would be "preconditions" that are really just unresolved sub-questions ("is your team junior-heavy?") rather than tripwires that flip.
- **Web-search use:** **substantively in the answer pass**, on at least 2 of these threads: Cohen on review yield; Bacchelli & Bird on modern code review at Microsoft; Williams/Kessler on PP cost premium; SmartBear / industry survey data; any meta-analyses on PP. Treat as leads.
- **Category-shape: biggest predicted miss.** If I'm wrong somewhere, it's most likely on *Test-the-assumption* (predicted swell but possibly the operator can't grow it without ground truth) or on *Decision-stakes* (carried as a hypothesis from 005 - one prior observation isn't enough to assume it generalizes).
- **Edge-watch:** **no prediction on new edges**. *Operationalizes* could get a third appearance and promote; *symmetrizes* is plausible if costs of wrong-A vs. wrong-B mirror each other across the two practices. Not predicting either - just watching.
- **Convergence honesty:** I will state confidence explicitly. If the run lands in honest-non-resolution territory, the verdict should *say* that rather than dress it up as P7. The operator's framing - "do not pre-decide" and "either is fine if honest; both are findings" - is the ceiling on this engine's certainty, and I should respect it.

### Other anchors

- **Embedded sub-assumptions in the seed:** "value" is fungible across the two practices (it isn't necessarily); the comparison is well-defined at all (it isn't necessarily); both practices have stable enough definitions to compare (they don't, see Probe the terms); "more valuable" implies an aggregate over teams/contexts rather than a context-specific judgment.
- **Self-application risk:** this isn't a methodology seed like 003-004-005 were. Resist the urge to make it one.

## Diverge - Round 1 questions

Tagged by category. Operator: cross out junk, star (★) what's worth pursuing, add anything missing.

*Intake-filter note:* I generated ~35 candidate questions and trimmed ~7 before this list (mostly duplicates and questions that resolved into others). Per the still-candidate quality-gate-at-intake idea; runs 003 and 005 each tried this implicitly without moving the prune ratio decisively. I'm trying again, not asserting it worked.

### Probe the terms (what must be true for this to even parse?)
* 1. "Code review" - which species? Async PR review (the modern default), formal Fagan-style inspection, synchronous over-the-shoulder review, tool-mediated review with required approvers, lightweight advisory review with no merge gate? These have different cost structures and different outputs; the seed silently picks one or pretends they're interchangeable.
* 2. "Pair programming" - which species? Strict driver/navigator with strong style discipline, casual side-by-side, remote pair via screen-share, mob (3+) programming, occasional pairing on hard problems vs. full-time pairing as the team's default mode? Same problem as Q1.
* 3. "More valuable" - to whom (developer, team, org, end user)? Measured how (defects caught, defects prevented, knowledge spread, time-to-merge, throughput, retention, morale, onboarding speed)? Over what timescale (per-commit, per-quarter, per-team-lifetime)? Different choices yield different verdicts.
* 4. "Valuable" - as a fungible scalar across all these dimensions, or as a vector that doesn't reduce? The seed assumes the former; the practices may not actually compete on the same axis.
~~5. Is the comparison "review *instead of* pair," or "review *in addition to* pair," or "review *as a substitute for* pair when pair is impractical"? The substitution context determines whether the comparison is even well-formed.~~

### Follows-from (if true, then...)
* 6. If true, then teams that have shifted from pair-default to review-default should be observable to have improved on whichever value-dimension the claim picks - and the magnitude should beat the noise floor of normal team variation.
* 7. If true, then the ~2x labor cost of pair programming is not recovered by value created. The seed implicitly makes a productivity claim that should be checkable against the cost-premium literature on PP.

### Conditions / boundaries (when does this hold and when doesn't it?)
~~8. Does the claim hold across team experience levels, or is it asymmetric - e.g., review wins for senior-heavy teams (low knowledge-transfer need); pair wins for junior-heavy or mixed (high knowledge-transfer need)?~~
* 9. Does it hold across work types - novel/exploratory work (where pair's real-time design conversation may dominate) vs. well-understood/routine work (where async review's batching may dominate)?
* 10. Does it hold across colocation - colocated teams can pair cheaply; distributed/async teams can't pair without scheduling overhead. Does the seed silently assume one regime?
~~11. Does it hold across codebase characteristics - high-stakes/safety-critical code (where formal review's defect-detection track record is strong) vs. exploratory/throwaway code (where the overhead doesn't pay off either way)?~~
~~12. Does it hold across the practice's *maturity in the team* - new-to-the-team PP often underperforms because the team hasn't built the social skills; same for new-to-the-team review. Is the comparison about steady-state or about adoption?~~

### Evidence questions (what would settle this?)
~~13. What does the empirical literature actually find? Specifically: Cohen's review yield numbers; Bacchelli & Bird's qualitative work on modern code review at Microsoft; Williams/Kessler and follow-ups on PP cost premium and quality; any meta-analyses on PP outcomes; SmartBear or similar industry-survey data on review.~~
* 14. What are the *measurement validities* in those studies? Defect detection is much easier to measure than knowledge transfer or long-term codebase health; the literature may be biased toward what's measurable, not what's valuable.
~~15. Where's the publication / advocacy bias on each side? PP literature has historically come heavily from PP advocates; review literature has been shaped by tool-vendor interests (SmartBear, GitHub). Both deserve a skeptical read.~~
* 16. Is there a natural experiment - teams that have done both at scale and have credible internal data on the comparison? (Microsoft, Google, Pivotal, Menlo Innovations historically; what do their public accounts say?)

### Competing / nuanced claims
~~17. Competing: the two practices serve *different functions* and the comparison is a category error. Review catches defects in finished work and propagates standards; pair prevents defects in flight and propagates tacit knowledge. Asking which is "more valuable" is like asking whether brakes or steering are more valuable.~~
* 18. Competing: *something else* dominates both - automated testing, type systems, design review upstream, small batch sizes, trunk-based development. The review-vs-pair frame may be local optimization on a dimension that doesn't matter much given a strong test/CI pipeline.
~~19. Nuanced: the comparison shifts dramatically with substitution context. Review-vs-no-review is a strong win for review; pair-vs-no-pair is a strong win for pair on knowledge transfer; review-vs-pair is the weakest, most context-dependent comparison of the three.~~
* 20. Nuanced: mob programming may dominate both for certain kinds of work (cross-functional, knowledge-spreading, high-uncertainty), and is absent from the seed's two-way comparison.

### Test-the-assumption / self-checks
~~21. The seed restates the *industry default*. Code review is what most teams do; pair programming is the contrarian practice. Is the assumption load-bearing or just incumbent? An assumption that flatters the status quo deserves extra skepticism.~~
~~22. Who is the operator likely to have heard this from, and what stake do they have in defending the review-default? (Tooling vendors; org leads who already manage to a review-default; engineers who've never seriously practiced PP.) The seed may be a meme more than a finding.~~
~~23. Reverse test: if someone said "pair programming is more valuable than code review," what evidence would the operator find convincing? If the same evidence-bar would settle either direction, the assumption is symmetric and the claim's *direction* is the operator's prior, not the data's. If the bar is asymmetric, why?~~
* 24. Does the seed silently assume the two practices are *measurable on the same scale at all*? If the value-vector doesn't reduce (per Q4), then "more valuable" is malformed and the assumption can't be true or false in the way it claims.

### Decision-stakes probes
* 25. Cost of being wrong, direction A (defaulting to review when pair would be better): slower onboarding, weaker tacit-knowledge spread, defect debt that surfaces later, possible team-cohesion costs. Lower visible but compounds over time.
* 26. Cost of being wrong, direction B (defaulting to pair when review would be better): roughly 2x labor on coded hours, scheduling friction with distributed work, possible burnout from sustained pairing, weaker async record-keeping. Highly visible immediately.
* 27. Comparison set: the decision isn't binary. It's review-only / pair-only / both / neither / mob / review-plus-occasional-pairing / pair-plus-occasional-async-review / design-review-upstream-plus-light-code-review. Without naming the comparison set, "more valuable" has no operational meaning.
~~28. Threshold: what would "warranted enough to default to review across this team's work" actually mean operationally? A defect-rate target? A team-survey threshold? A throughput delta vs. a comparison period? If no operational threshold exists, the assumption can't really be acted on as a decision.~~

### Generative (what does this claim let us do?)
~~29. If true, the assumption sanctions investing in review tooling, reviewer-load management, and review-skill training over pairing infrastructure, scheduled pair time, and remote-pair tooling. Is *that* portfolio shift what the operator would actually do with the verdict, or is something else?~~

### New categories invented this run
- *Measurement-validity probes*: questions about whether the dimensions on which "value" is measured in the available literature actually correspond to what teams care about. Adjacent to Evidence (which asks "what would settle this") and Probe-the-terms (which asks "what does 'value' mean"), but distinct: this category asks **whether the measurement instruments are valid for the construct, separate from whether the data exist or what 'value' means in the abstract**. Surfaced specifically by Q14 above.

## Operator notes / prune
- This was hard. Every point seems worth addressing, just not all at once right now. I starred the points that felt like they could deliver the most value *right now* and crossed out everything else.

**Engine note on the prune (added by engine, not operator):** The prune itself is the first major finding of the run. Compare to run 005, where operator notes on (5), (6), (11), (15), (16), (22), (23), (24), (25), and an unnumbered paragraph supplied substantive constraints that the answer pass leaned on. Here, the operator added zero inline answers or constraints - one global meta-note about accessibility, and that's it. **Prune ratio 16/29 = 55%** (slightly *higher* than 005's 53%, contradicting my 35-45% prediction). Volume wasn't the differentiator; *depth and style* were. The operator did exactly what they predicted in the seed - couldn't dispatch from experience - and the prune is correspondingly thin in analytical content. The answer pass will have to carry the work.

## Answer pass - Round 1

**Cluster:** Q3, Q27, Q25+Q26 (paired), Q18.
**Why this cluster:** Decision-oriented chain - define what's being compared (Q3: what counts as "value"), name the actual comparison set (Q27: review-only vs. pair-only vs. both vs. mob vs. ...), assess cost-of-being-wrong in each direction (Q25/Q26), and check whether something *outside* the comparison dominates both (Q18). Q4 and Q24 (value as scalar vs. vector) feed into A3 as a constraint rather than as a separate answer. Q14 and Q16 (measurement validity; natural experiments) feed into A18 and the verdict as evidence-discipline constraints. Q1, Q2 (which species of each practice) get partial treatment in A3 and A27, then re-surface in Open Questions.

**Web-search leads used (treat as leads, not citations; verify before quoting):**
- *Hannay, Dybå, Arisholm, Sjøberg (2009).* "The effectiveness of pair programming: A meta-analysis." Information and Software Technology. Reported pooled cost premium ~17%, defect-reduction effect size Cohen's d ≈ 0.3-0.5 (small-to-medium), highly context-variable.
- *Bacchelli & Bird (2013).* "Expectations, outcomes, and challenges of modern code review." ICSE 2013. Survey/interview study at Microsoft on CodeFlow. Headline finding: developers *expect* review to catch defects, but in practice the review process's *delivered* value is dominated by knowledge transfer, norm enforcement, and discussion - not by defect detection. Most severe defects are found by testing, not review.
- *Williams & Kessler* literature (Pair Programming Illuminated, follow-ups): broadly cited for the cost-premium framing; numbers I'm quoting come from Hannay's meta-analysis, which absorbed Williams's experiments.

### A3 - What does "more valuable" mean here?

The seed assumes "value" is a scalar that lets us compare the two practices on a single axis. It isn't. The operator's prune kept both Q3 and Q4, which is exactly the right pair - Q3 names the dimensions, Q4 challenges the commensurability.

What the literature actually shows the two practices deliver (overlapping but not identical):

| Value dimension | Code review delivers... | Pair programming delivers... |
| --- | --- | --- |
| Defect detection (in-band) | Modest (severe bugs mostly caught by tests, per Bacchelli & Bird); strong for style/correctness conventions | Modest-to-moderate (Hannay: d ≈ 0.3-0.5 on defect reduction) |
| Knowledge transfer | Surprisingly strong (Bacchelli & Bird's headline finding) | Very strong (the practice's traditional advocacy point) |
| Norm/style propagation | Strong, especially with required-approver gating | Moderate; informal and tacit |
| Tacit-skill transfer (how to think about a problem) | Weak - the artifact is finished work, not the work-in-progress | Strong - that's exactly what PP exposes |
| Async record / decision archive | Strong - PR threads are searchable artifacts | Weak - conversation is ephemeral unless deliberately captured |
| Throughput (raw) | High - reviewers batch, work parallelizes | Lower per-coded-hour; ~17% cost premium per Hannay |
| Onboarding speed | Moderate - new devs read PRs and learn | High - new devs absorb tacit context fast |
| Schedule flexibility | High - async, distributed-friendly | Low - requires sync time, especially across timezones |

The dimensions are correlated but not collinear. **Value is a vector, not a scalar.** The seed's "more valuable" forces a reduction the practices don't actually admit.

That said, the reduction can be made for a *specific operator with a specific objective*. An operator who is optimizing for async-distributed throughput plus searchable decision archives will rank review higher; an operator optimizing for tacit-skill transfer on a junior-heavy team will rank pair higher. Neither operator is wrong; they're solving different problems and the seed pretends they're the same problem.

**Implication for the decision:** the assumption as written is not decidable. The decidable version is *"For [this team, this work-mix, this objective], code review is more valuable than pair programming."* Without those three slots filled, the question doesn't have a truth value.

### A27 - What's the actual comparison set?

The operator's prune of Q27 (kept it) but struck Q5 (substitution context) - which leaves the comparison-set question open without the context that scopes it. The two questions belong together.

The real comparison set is not review-vs-pair. It's at least:

1. **Review-only** (modern industry default: async PR review on every merge, no pair).
2. **Pair-only** (XP-style: full-time pairing, optional or minimal review).
3. **Both** (pair on hard problems + review on every merge; the common-sense hybrid).
4. **Mob/ensemble** (3+ people on one problem, often with no separate review step).
5. **Neither** (solo work + tests + CI + design review upstream).
6. **Review + occasional pairing** (review-default, pair when stuck or onboarding).
7. **Pair + lightweight async review** (pair-default, review as a sanity check for solo PRs).

The seed binarizes a six-or-seven-way choice. Of those seven, options (3), (6), and (7) are roughly indistinguishable in practice and probably together describe what *most effective teams actually do*. The interesting comparisons are:

- (1) vs. (3): does adding pairing-on-hard-problems to a review-default team help enough to justify the cost? (Probably yes, especially for novel work and onboarding; cheap to try.)
- (2) vs. (3): does adding async review to a pair-default team help enough? (Probably yes; the async record alone is worth it for distributed teams.)
- (3) vs. (4): when does mob/ensemble dominate? (High-uncertainty, cross-functional, knowledge-spreading work.)
- (5) as the cheap-skate baseline: how much of (3)'s value is from review/pair vs. from tests + CI + small batches + design discipline?

**Implication for the decision:** the well-formed decision is rarely "review-or-pair" - it's "pair-as-supplement (where, when, how much)" given that some form of review is the practical default for any team that wants merge gates and async records. The seed's frame ("more valuable than") obscures that the realistic choice is *additive*, not *substitutive*.

This is **a soft form of "the comparison is a category error"** (struck Q17), but the operator's prune was right to cut Q17 in its strong form. The comparison isn't strictly a category error - the two practices *do* compete for the same hours and budget when a team has to allocate scarce engineering time. The competition is real on the dimension of time; it's just that the *value* dimensions are largely orthogonal.

### A25/A26 - Cost of being wrong in each direction

The operator kept Q25, Q26, and Q27 - the decision-stakes triad. Pairing the cost-asymmetry analyses across the two directions:

**Wrong-direction A: assume review > pair, default to review-only, when adding pairing would have been better.**
- Visibility: low. Costs accrue as defect debt that shows up months later, slow onboarding for new hires, tacit-knowledge silos, and design issues that the async review process couldn't surface because the design happened before the PR.
- Magnitude: compounding. Bacchelli & Bird's finding cuts here - if review's delivered value is mostly knowledge transfer, and you're already getting that, the marginal cost of missing PP-specific value (tacit-skill transfer, real-time design conversation) is modest *per quarter* but accumulates as a team gets more junior-heavy or more distributed.
- Reversibility: moderate. A team can add pairing later; the lost time and exits aren't recoverable, but the practice itself can be adopted.
- Detection: hard. The team won't see the counterfactual; failures look like normal team variation.

**Wrong-direction B: assume pair > review, default to pair-only or pair-heavy, when review-default would have been better.**
- Visibility: high. The ~17% cost premium (Hannay) is felt on the schedule immediately. Scheduling friction for distributed teams is felt in week one. Burnout from sustained pairing shows up in months.
- Magnitude: linear and felt. Throughput shortfalls are visible in delivery cadence; the absence of searchable async decision archives is felt every time someone asks "why did we do it this way" six months later.
- Reversibility: high. A team can add async review or shift to a hybrid quickly; the tooling is mature and the cultural shift is smaller than the reverse.
- Detection: easy. The pain is in-band.

**Asymmetry, reframed:** the wrong-directions are not just asymmetric in visibility (the standard A27-style move). They're asymmetric on a *second* axis: **wrong-A degrades the team's long-term capacity** (juniors don't get up to speed, tacit knowledge concentrates in seniors, design problems compound); **wrong-B degrades short-term delivery and cohesion** (throughput drops, distributed team friction rises). These are different *types* of damage, not just different *amounts*.

For an operator deciding now: wrong-B is the one that will get you fired; wrong-A is the one that will degrade the team you eventually inherit or build. The decision risk depends heavily on the operator's time horizon and what they're optimizing for. (Tied back to A3: the value vector doesn't reduce, and the cost vector doesn't either.)

### A18 - What dominates both?

The operator's prune kept Q18 (something else dominates) but struck Q13 (literature dump on each side) and Q15 (publication bias). Read together, that's a signal: the operator wants to know what *actually moves the needle*, not what each camp's literature claims.

Bacchelli & Bird's finding is the most disruptive piece of evidence in this whole question set. **At Microsoft - one of the largest, most thoroughly-tooled code-review shops on Earth - severe defects are mostly caught by testing, not review.** Review's delivered value is knowledge transfer and norm enforcement. That finding, if it generalizes, means:

- The standard mental model of code review (review = catching bugs) is significantly wrong about what review is *for*. Review and pair programming both deliver mostly knowledge transfer; they differ in *how* they deliver it (artifact-mediated, async, durable vs. conversation-mediated, sync, tacit) and in *what else* they deliver alongside.
- Once that's recognized, the practice that *actually* dominates both for defect detection is **the test/CI/type-system pipeline** - the thing the operator kept Q18 specifically to ask about. This isn't a rhetorical reframe; it's the empirical finding.

Other candidates for dominance:
- **Small batch sizes + trunk-based development:** reduces the per-change risk that either practice would catch.
- **Design review upstream** (before code is written): catches the most expensive class of mistakes - the ones that would survive both review and pairing because they're not visible at the code level.
- **Strong type systems + static analysis:** catches a class of defects that humans, paired or otherwise, are reliably bad at catching.
- **On-call and incident review:** the *only* practice that gets feedback on what actually broke in production. Both review and pair are working with incomplete information about which defects matter.

**Implication for the decision:** for an operator with a fixed engineering-time budget, *neither* code review nor pair programming is the highest-leverage thing to invest in if tests, CI, type systems, batch size, and design discipline are weak. Both practices are roughly orthogonal-and-complementary on the dimensions where they deliver value (knowledge + tacit transfer + norms); both are dominated by upstream and tooling investments on the dimension where the seed implies they compete (defect prevention).

**This is the answer that, if right, would actually change the operator's decision.** The decision isn't "review or pair"; it's "have I invested adequately upstream of the choice between review and pair." If yes, the review-vs-pair choice is real but second-order and largely context-dependent. If no, the choice is a distraction from higher-leverage investments.

## Interactions between answers

- **A3 *reframes* A27.** Once value is recognized as a vector (A3), the comparison-set question (A27) stops being "which option ranks higher" and becomes "which options cover which dimensions of the vector." That's a different shape of decision - it's portfolio composition, not selection.
- **Bacchelli & Bird's finding *contextualizes* A25/A26.** The cost-asymmetry analysis assumed (implicitly) that review and pair both deliver primarily defect detection. If review's delivered value is mostly knowledge transfer (B&B), then wrong-A's "defect debt" cost is overstated - review wasn't catching those defects anyway. Wrong-A's *real* cost is concentrated on tacit-skill transfer and design-level issues, both of which pair handles better. This sharpens A25 rather than weakens it.
- **A18 *deflates* the entire seed.** If tests + CI + type systems + batch size dominate both practices on the defect dimension, and the practices deliver mostly orthogonal knowledge-transfer modalities, then "review > pair" is the wrong question to even be asking with limited decision-attention. The seed turns out to be a *local* comparison embedded in a question the operator should be asking *one level up*.
- **A27 *operationalizes* A3.** A3 says value is a vector; A27 names the actual portfolio choices that let an operator allocate against that vector. A27 turns the abstract "vector, not scalar" framing into something the operator can actually decide about. **This is a third candidate appearance of the *operationalizes* edge** (A15→A28 and A28→A29 in run 005). One within-run pair plus one cross-run instance is a different evidence shape than 005's two-in-one-cluster; flagging for engine-notes promotion discussion. The distinguishing feature is still "converts a criterion into something monitorable/actionable," which holds here.
- ***Symmetrizes* candidate: weak.** Wrong-A and wrong-B in A25/A26 have *symmetric structure* (same axes, opposite directions) but *asymmetric content* on those axes (long-term capacity vs. short-term delivery). That's closer to *symmetrizes* than 005's wrong-A/wrong-B was, but I'm not promoting from this. Two appearances on different cast shapes (003: benefit/cost-side consent; 004: hopes-mirror-fears) were already enough to promote in engine-notes. This would be a third. Worth a flag for the operator's review of engine-notes; not unilaterally adding from this run.
- **New edge candidate: *constrains-the-decidability*.** A3's "value is a vector" doesn't *reframe* the seed (the seed's words still mean what they meant); it *changes whether the seed can be decided at all*. Without filling A3's three slots (team, work-mix, objective), the seed has no truth value. This is a different shape from contextualize/reframe/operationalize. **One instance is not enough to propose this as an edge type**; flagging it for watching, not adding.

## Convergence / verdict

**Confidence: low on the seed as stated; moderate on the reframed decision; high on the meta-finding about the run.**

The seed as stated - "Code review is more valuable than pair programming" - is **not decidable as written**. It assumes value is a commensurable scalar (it isn't), assumes a binary comparison set (it's at least seven-way), and assumes the comparison is the right level of decision (probably not - upstream investments dominate).

The reframed, decidable version - "For [this team, this work-mix, this objective], should the team default to review-only, pair-only, or some hybrid?" - has a moderate-confidence answer:

- **Most teams should run a review-default hybrid** with pairing reserved for novel/hard work and onboarding, *not because review is more valuable than pair, but because async PR review provides a durable decision archive and merge gate that distributed-modern engineering practice depends on*. Pair adds tacit-skill transfer and real-time design conversation, which review can't substitute for - but it does so additively, not substitutively.
- **The choice rarely matters as much as upstream investments.** Strong tests + CI + type systems + small batch sizes + upstream design review dominate both practices on the dimension where the seed implies they compete (defect prevention). If those upstream investments are weak, the review-vs-pair question is a distraction.

**This is not P7's precondition-monitoring shape, and pretending it were would be fake-P7 (the failure mode I flagged in pre-flight).** The "preconditions" here would be things like "is your team distributed?" or "is your team junior-heavy?" - those aren't tripwires that flip; they're stable team properties that determine which slot of A3 the operator is in. Calling them preconditions would be borrowing 005's vocabulary without 005's mechanism.

**What this is, shape-wise:** a **decidability-reframe** - the seed gets dissolved into a different, well-formed question, and the well-formed question gets a verdict-with-conditions backed by literature leads. It's closer to P2 (verdict-with-conditions) than P7, but with a P7-shaped step in the middle (the decidability check). I predicted 60% P2-like / 30% P7 / 10% honest non-resolution; the actual landing is something like 65% P2-with-decidability-step / 25% honest non-resolution ("the seed as stated is malformed") / 10% something else. Close to prediction, but the *decidability check* itself is a feature I didn't name in pre-flight.

**What would change confidence:**
- *Upward (on the reframed answer):* a natural-experiment study of teams that genuinely tried pair-default for 6+ months at scale and have measured outcomes. Bacchelli & Bird is review-side data; I don't have a comparably-thorough modern study on the pair-default side.
- *Upward (on the decidability claim):* a survey of practitioners on which slot of A3 they're actually in, to see whether the slot-filling is genuinely team-specific or whether one slot dominates in modern industry.
- *Downward:* evidence that pair programming's measured cost premium (~17%, Hannay) is significantly higher in distributed/remote settings (likely true, not directly studied at scale), which would push the well-formed answer further toward review-default for the most common modern context.

## Open questions / off-ramps

- **Q1, Q2 (which species of each practice)** are still mostly unanswered. The A3 table papered over them by aggregating; a follow-on could decompose "code review" into formal/sync/async/lightweight species and "pair programming" into strict-XP/casual/mob species, and rerun A27's comparison-set analysis with those decompositions. **Probably the highest-leverage follow-on** because the species choice may matter more than the practice choice.
- **Q14 (measurement validity)** is partially addressed via Bacchelli & Bird (the *expectations vs. outcomes* gap is exactly a measurement-validity problem - what people measure isn't what review actually delivers). A dedicated run on measurement-validity-as-a-construct could promote the new candidate category to a proper engine-notes entry.
- **Q16 (natural experiments at scale)** wasn't directly answered. Bacchelli & Bird is the natural experiment for review; the equivalent for pair-default at scale is missing from this run. A targeted P2-style run on Pivotal's documented PP practice, Menlo Innovations' all-pair model, or any modern remote-pair-default shop would fill the gap.
- **Gateway intent surfaced: *portfolio-composition*.** A3 reframes the decision as portfolio composition across a value-vector rather than selection. This is adjacent to *Applicative* but different - applicative is "what should I do with this finding," portfolio-composition is "given a vector of value-dimensions and a budget, what's the right mix of practices?" Candidate new intent; one observation isn't enough to coin it formally, but worth flagging.
- **Gateway intent surfaced: *upstream-leverage*.** A18 keeps pushing the decision one level up (review vs. pair → both vs. tests/CI/design → all of those vs. team composition and product strategy). This is a recurring move and may itself be a candidate intent or, more likely, **a recurring engine behavior worth naming** (the "decide one level up" move) for engine-notes.
- **Concrete-example off-ramp:** per engine-notes' "analyze representative, concrete examples [medium]," the verdict above would benefit from being run against a specific team the operator can name. The general-sounding rule ("most teams should run a review-default hybrid") is exactly the shape that needs the concrete-example check. Worth doing before the verdict is trusted as guidance.

## Process observations vs. prior runs

**The central question - role effect or operator-expertise effect?**

The evidence from this run points **strongly to operator-expertise effect**, with one important qualification.

**Headline:** The role (Assumption) + intent (Decision-oriented) combination did *not* mechanically produce run 005's prune-as-analytical-center pattern. The operator's prune here was a *filter* (mark accessible vs. wait), not an analytical contribution. The answer pass had to do the substantive work that the prune did in 005. Same role, same intent, same template; very different prune behavior.

**The qualification:** the operator's *meta-note* on the prune ("this was hard; I starred what's accessible right now") is itself analytically useful - it told the engine which dimensions of the decision the operator actually wants to act on, which scoped the cluster and the answer pass. So the prune wasn't *empty* of analytical content; it just contributed at the meta-level (which questions to answer first) rather than at the content level (what the answers are). That's a real, distinct contribution shape - call it **prune-as-prioritization** - and it's different from both 005's *prune-as-answer-generation* and 003's *intra-round dependency* / 004's *inter-round deferral*.

**Predictions check:**

| Prediction | Actual | Verdict |
| --- | --- | --- |
| Prune ratio 35-45% kept | 16/29 = **55%** | **Wrong.** Operator kept *more*, because they couldn't dispatch via constraint-style notes; the alternative to keeping was striking, and most questions felt worth keeping. The mechanism I predicted (more deferrals) didn't materialize - operator just starred or struck. |
| Deferrals/reframes outnumber answers | Zero of either; one global meta-note | **Directionally right, mechanism wrong.** The prune was *not* answer-style - that part of the prediction held. But it was also not deferral-style. The actual style was *triage* (accessible-now vs. not). |
| Answer-pass heavier than 005 | 4 answers, longer than 005's | **Right.** As predicted. |
| Output shape: 60% P2-like / 30% P7 / 10% non-resolution | Landed at ~65% P2-with-decidability-step / 25% non-resolution / 10% else | **Roughly right** on probability, but the *decidability-reframe* step wasn't named in pre-flight. P7 was correctly disfavored; fake-P7 was correctly avoided. |
| Web-search substantive | Used 2 leads (Hannay; Bacchelli & Bird) as predicted | **Right.** |
| Biggest miss: Test-the-assumption or Decision-stakes | Test-the-assumption shrank harder than predicted (4 of 4 struck); Decision-stakes held strong (3 of 4 kept). **Decision-stakes survived a second run** - candidate for promotion in seed-patterns from "carried from 005" to "established across two runs" | New finding. |

**Category-shape results vs. prediction:**

| Category | Generated | Kept | Predicted shift | Hit/Miss |
| --- | --- | --- | --- | --- |
| Probe the terms | 5 | 4 | swell | **Hit** (biggest category, 4/4 of starred-most-actionable). |
| Follows-from | 2 | 2 | shrink | Hit. Small but high-yield, same shape as 005. |
| Conditions / boundaries | 5 | 2 | swell | **Partial miss** - generated as predicted, but operator pruned hard because conditional questions felt "wait to build up to." |
| Evidence | 4 | 2 | swell strongly | **Miss** - operator pruned the literature-survey question and the publication-bias question, kept measurement-validity and natural-experiment. Evidence didn't swell *in operator's prune*; it was de-emphasized as "literature work to do later." |
| Competing/nuanced | 4 | 2 | moderate | Hit. |
| Test-the-assumption | 4 | 1 | swell | **Big miss** - operator struck 3/4. As predicted in the "biggest miss" pre-flight note. Mechanism: without ground truth, self-checks read as "questions I'd need to answer myself" not "questions I can dispatch." |
| Decision-stakes | 4 | 3 | moderate-to-swell | **Hit, and important** - category survived a second run with strong operator interest. |
| Generative | 1 | 0 | shrink | Hit. |

**New findings:**

1. **Prune-as-prioritization is a fourth prune pattern**, distinct from prune-as-filter (runs 001-002), intra-round dependency (003), inter-round deferral (004), and prune-as-answer-generation (005). Mechanism: operator can't supply ground truth, but *can* signal which questions they want to invest attention in *now* vs. *later*. Useful for scoping the answer-pass cluster. Candidate for engine-notes.

2. **Decision-stakes survived a second run.** Generated 4, kept 3, formed the spine of the answer cluster - same pattern as 005. Two runs with a coherent category usage is enough to promote from "coined in run 005" to "established starter category for Decision-oriented intent." Candidate for seed-patterns.

3. **P7's prune-as-analytical-center pattern is operator-expertise-bound, not role-bound.** Run 005 looked role-driven; run 006 with the same role and intent on an unfamiliar assumption produced a completely different prune shape. The output shape (verdict-with-conditions + decidability-reframe) is *also* different from 005's precondition-monitoring shape - which means **the P7-variant in seed-patterns is now a distinct pattern, not a variant of P7**. Proposing: rename to **P7' (P7-prime): Decision-oriented Assumption seed, less-familiar operator**, with its own output shape (decidability-reframe + verdict-with-conditions) and its own prune behavior (prune-as-prioritization). P7 and P7' share a name family because they share role and intent, but mechanically they're different patterns.

4. ***Operationalizes* now has three appearances** (A15→A28 and A28→A29 in 005; A27→A3 in this run). Per the engine-notes promotion threshold ("two appearances on different cast shapes" was enough for *symmetrizes*), three appearances should be enough to promote *operationalizes* from candidate to medium. **Recommending promotion.**

5. ***Symmetrizes* near-third-appearance** (wrong-A vs. wrong-B in A25/A26 has the symmetric structure but asymmetric content). Not promoting; flagging.

6. **New candidate edge: *constrains-the-decidability*.** A3's "value is a vector" doesn't reframe - it makes the seed undecidable as written until slots are filled. One instance; flagging for watching.

7. **Contradicts a current engine-notes belief?** Partial: engine-notes says "Initial role still matters [medium]" and notes that run 005 showed the role's biggest effect was on the prune. This run shows that *the role's effect on the prune was operator-expertise-mediated*. The belief should be updated to: "role=Assumption with an *experienced* operator shifts the locus to the prune; role=Assumption with a *less-familiar* operator shifts the locus to the answer pass and produces a decidability-reframe." Same role, different operator, different locus.

8. **The "decide one level up" move (A18)** - the engine repeatedly pushed the decision upstream (review-vs-pair → tests/CI/types dominate → upstream design dominates that). This is plausibly a recurring engine behavior worth naming. Not yet ready for engine-notes; watch in future runs.

9. **Skipped one prediction check honesty:** I predicted "either is fine if honest; both are findings" - and the operator's prune-as-prioritization pattern *is* a real finding even though it broke my mechanism prediction. The run is honest about pointing toward operator-expertise-effect, which was the framing-question.

## What I'd do next

1. **Update seed-patterns.md** (highest leverage, smallest change):
   - Rename P7-variant to **P7'** and promote from open to demonstrated by run 006, with the distinct output shape (decidability-reframe + verdict-with-conditions) and prune behavior (prune-as-prioritization).
   - Add *Decision-stakes probes* to the "Starter categories by intent" entry for **Decision-oriented** as an *established* category (two runs), not just a 005 coinage. Note specifically: cost-of-being-wrong in each direction; comparison-set naming; threshold operationalization.
   - Add a brief note under P7 vs. P7': the operator's familiarity with the assumption is the *determinant variable*, not the role - choose pattern based on operator stance, not on seed phrasing.

2. **Update engine-notes.md** (medium leverage, several small changes):
   - "Initial role still matters" - add that role=Assumption's locus-shifting effect is *operator-expertise-mediated*; same role with familiar vs. unfamiliar operator produces different loci.
   - "Operator prune surfaces dependency structure" - add **prune-as-prioritization** as a fourth pattern (operator triages "accessible now" vs. "build up to later" without supplying analytical content).
   - "Meta-edges" - **promote *operationalizes* from candidate to medium** (three appearances across two runs). Watch-flag *constrains-the-decidability* as a new candidate.
   - "Verdict is sometimes the right output" - add **decidability-reframe + verdict-with-conditions** as a sixth observed output shape, distinct from precondition-monitoring (run 005) and verdict-with-confidence (run 002). The distinguishing feature is the explicit step where the seed is *dissolved* into a well-formed decidable question before any verdict is rendered.

3. **Concrete-example follow-on** (per engine-notes' "analyze representative, concrete examples [medium]"): pick a real team the operator can name and run the A3 slot-filling on them. Does the general rule ("most teams should run a review-default hybrid") survive contact with a specific case? Highest-leverage way to test whether the verdict is real guidance or comfortable platitude.

4. **Possible Q1/Q2 follow-on** (decomposition by species): the Probe-the-terms cluster (Q1, Q2) was kept but largely papered over. A run that explicitly decomposes "code review" and "pair programming" into species and runs A27's comparison-set analysis on the decomposition could be substantially sharper. **Risk:** could collapse into a P3-style axis-map, which is fine but is a different pattern from what 006 just demonstrated.

5. **Possible empirical sub-run on natural experiments** (Q16): a P2-style sweep on Pivotal / Menlo Innovations / any modern remote-pair-default shop. Symmetrical to Bacchelli & Bird but for the pair-default side. Would lift A18's "upstream-investment dominates" claim from "plausible from one study" to "checkable against two."
