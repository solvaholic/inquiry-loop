# Seed patterns

Operational suggestions for operators choosing which inquiry-loop run to do next. Distinct from `engine-notes.md` (which describes *engine behavior*); this file describes *which seeds and intents have worked together, and what they're useful for*.

Each pattern names:

1. **Shape** - claim type + initial role + intent.
2. **Produces** - the kind of output the answer pass tends to deliver.
3. **Prerequisites** - prior runs whose outputs strongly improve this one.
4. **Opens** - follow-on runs or gateway intents this one tends to surface.
5. **Demonstrated by** - the run(s) where the pattern was observed. If a pattern isn't demonstrated yet, it's marked **(predicted, untested)** - treat with caution.

Patterns are descriptive, not prescriptive. If a seed doesn't fit any of these, that's fine; running it teaches us a new pattern.

---

## Demonstrated patterns

### P1. Definitional claim, role=Claim, intent=Interpretive
- **Shape:** A claim that turns on what its words *mean* (philosophical, framing-y, definitional). Role=Claim. Intent=Interpretive.
- **Produces:** A meaning-map - several competing readings of the claim, with each reading's commitments and consequences sketched. Prose-dominant.
- **Prerequisites:** None. Good entry point for a topic.
- **Opens:** Self-application questions ("does the claim apply to itself?"); *Adversarial* (test the claim against a hostile reading); *Generative* (what does the claim let us do?).
- **Demonstrated by:** [001-truth-edges-of-attention](../runs/001-truth-edges-of-attention.md).
- **Notes:** Web-search is usually not needed; "answering" means naming positions and testing fit. The interesting reframings often appear *between* answers in the cluster.

### P2. Empirical claim, role=Claim, intent=Evaluative
- **Shape:** A claim with an empirically-testable structure (comparison of groups, dose-response, effect-size, correlation). Role=Claim. Intent=Evaluative.
- **Produces:** A verdict with explicit confidence level and what would change it.
- **Prerequisites:** None.
- **Opens:** *Applicative* (what should I do about this for myself or others?); *Adversarial* (build the strongest counter-case); *Conditional* (when does this hold?).
- **Demonstrated by:** [002-sleep-and-exam-scores](../runs/002-sleep-and-exam-scores.md).
- **Notes:** Web-search is appropriate but its output is a *lead*, not a citation - verify before quoting. Provenance question (where did the claim come from?) is unusually load-bearing here; answer it first.

### P3. Normative question ("how might we..."), role=Question, intent=Synthetic
- **Shape:** A design or normative framing question, often containing several ambiguous terms that hide work. Role=Question. Intent=Synthetic.
- **Produces:** An axis-map - a list of decisions the operator (or their team) must commit to before the seed is well-formed. Prose-dominant with structured bullets.
- **Prerequisites:** None. Acts as the *prerequisite* for downstream design-oriented work on the same seed.
- **Opens:** *Stakeholder-map* (who's in the cast across each axis?); *Decision-oriented* (pick a position on each axis); *Adversarial* (argue against one of the axes); commensurability questions.
- **Demonstrated by:** [003-optimize-genai-benefit](../runs/003-optimize-genai-benefit.md).
- **Notes:** Question-as-role pulls hard toward *Probe-the-terms* and *Test-the-assumption*. Expect roughly half of generated questions to be pruned. Operator prune notes often describe *dependencies* between questions; the template should ask for these explicitly.

### P3.1. Comparative-superlative claim, role=Claim, intent=Synthetic
- **Shape:** A "X is the best/most/#1 lever for Y" claim - role=Claim on the surface, but the superlative *implies* a normative question ("best for what value function, over what comparison set, at what scope?"). Intent=Synthetic.
- **Produces:** A P3-style axis-map, reached via a distinctive first divergence move: **implied-question surfacing** (turn the claim back into the question it implicitly answers) *before* diverging normally. The axis-map then answers the recovered question. So this is a P3 sub-pattern, not a P2 verdict - the comparative-superlative is a disguised design question, not a testable empirical one.
- **Prerequisites:** None.
- **Opens:** *Adversarial* on the cost-displacement axis; *Decision-oriented* (locate a real team on the axes); *Stakeholder-map* (M1 chain); a P7-shaped concrete-example follow-on (apply the map to a lived context).
- **Demonstrated by:** [007-response-time-as-csat-lever](../runs/007-response-time-as-csat-lever.md).
- **Notes:** Watch for **P2 drift** - the empirical surface of a superlative ("response time correlates with CSAT") can pull the answer pass toward verdict-rendering; the pre-flight watch and the implied-question move both resist it. The prune here also demonstrated *prune-as-question-injection-into-interactions* (reassign a disclosed-bias probe from the cluster to the interactions section). Volume/prune: 38 generated, 21 kept (~55%), 5 starred - higher keep-rate than the P3 runs 003/004 (~47%) despite the normative-adjacent seed.

### P4. Continued seed, intent=Stakeholder-map, consuming a prior Synthetic run
- **Shape:** Same seed as a prior P3 run, but the intent shifts to mapping the cast, hopes/fears, and power dynamics.
- **Produces:** A tabular atlas - cast list(s) (often one per upstream axis), role-structure overlay (beneficiary / cost-bearer / decider), hopes/fears table, power-asymmetry table.
- **Prerequisites:** **A prior P3 (Synthetic) run on the same seed.** Without it, this run will re-litigate the axes instead of mapping stakeholders.
- **Opens:** Power-intersection round (which stakeholders does the team's available power actually reach?); *Wardley-map* (what's actively changing?); *Value-flow / impact-trace* (how does value reach end users, and at what cost?); *Self-application* (run the method on the producer of the analysis).
- **Demonstrated by:** [004-genai-stakeholder-map](../runs/004-genai-stakeholder-map.md).
- **Notes:** This run wanted *tables*, not prose - output medium followed intent. Bad-actor stakeholders belong in the map even when they're excluded from the *legitimate-solution* cast; the stakeholder map is usually wider than the solution map. Constraints from the prior run don't auto-transfer; verify scope before re-applying.

### P7. Working assumption, role=Assumption, intent=Decision-oriented, **experienced operator**
- **Shape:** A working assumption the operator is acting on (or seeing others act on), and wants to decide whether to keep acting on. Role=Assumption. Intent=Decision-oriented. **Operator is familiar with the assumption** - has lived experience or strong domain expertise to draw on.
- **Produces:** A confidence-and-risk assessment of the assumption, with **precondition-based monitoring tripwires** rather than output-based evaluation. The verdict is operational ("warranted while these preconditions hold; switch posture when a tripwire flips"), not epistemic. **The prune carries substantial analytical work** (prune-as-answer-generation): the operator dispatches self-checks inline with constraint-style notes, and the answer pass synthesizes those constraints.
- **Prerequisites:** None for the run itself. **Operator familiarity is the determinant variable** - if the operator does not hold the assumption strongly, use P7' instead.
- **Opens:** *Diagnostic / monitoring* (design concrete tripwires for the specific context); *Applicative* (act on the verdict); empirical sweep on the relevant literature (treat as leads); concrete-example follow-on (run the framework on a real episode the operator has lived through).
- **Demonstrated by:** [005-indirect-change-via-leverage](../runs/005-indirect-change-via-leverage.md).
- **Notes:** Where attribution is impossible (complex systems, no single-factor causation), output-based evaluation can't produce reliable signal; preconditions are the honest channel. Watch for two failure modes: (a) drift to P3-style axis-map because the seed has loaded terms, (b) drift to P2-style verdict because Decision-oriented sounds like Evaluative. Both would be findings.

### P7'. Same shape, **less-familiar operator**
- **Shape:** Same as P7 - role=Assumption, intent=Decision-oriented - but the operator is *not* deeply familiar with the assumption (they're testing one they're considering adopting, or one they encounter in others' work, or one they hold weakly).
- **Produces:** A **decidability-reframe followed by a verdict-with-conditions**. The seed often turns out to be malformed as stated (commensurability assumed but not warranted; binary that's really N-ary; comparison set under-named), and the run's first move is to dissolve it into a well-formed question before rendering any verdict. The answer pass carries the analytical weight; the prune *prioritizes* (prune-as-prioritization) but does not supply analytical content.
- **Prerequisites:** None for the run itself.
- **Opens:** Same as P7, plus concrete-example follow-on (highest leverage - the reframed verdict needs to be checked against a real case before it's trusted as guidance); species-decomposition follow-on if the seed's terms aggregate over importantly-different practices.
- **Demonstrated by:** [006-code-review-vs-pair-programming](../runs/006-code-review-vs-pair-programming.md).
- **Notes:** Web-search leans more substantively here than in P7 (operator doesn't have ground truth from experience, so external evidence becomes essential). Watch for **fake-P7**: naming "preconditions" that don't function as monitorable tripwires - if the proposed preconditions are really just unresolved sub-questions or stable team properties, the run is borrowing P7 vocabulary without P7's mechanism. The honest move is the decidability-reframe; don't dress it up as precondition-monitoring.

### P7 vs. P7': operator familiarity is the determinant
Same role, same intent, same template - **different operator stance produces different patterns**. P7 (familiar operator) produces precondition-monitoring; P7' (less-familiar operator) produces decidability-reframe. Choose the pattern based on operator stance, *not* on seed phrasing. The role+intent combo provides the opportunity for both; the operator fills it. Pre-flight should name the operator's stance explicitly (familiar / weakly-held / unfamiliar) before predicting output shape.

### P9. Empirical effect-size claim, role=Evidence, engine-task=Conditional/empirical, downstream=Adversarial, **unfamiliar operator**
- **Shape:** A comparative effect-size finding presented as *Evidence* (e.g., "group X had 35% fewer Y than group Z"). Engine-task intent = Conditional/empirical (map the conditions under which the effect holds, grows, attenuates, or vanishes). Downstream purpose = Adversarial (harvest attenuation/failure conditions into a counter-case). Operator is **unfamiliar** with the domain.
- **Produces:** A **moderator/confounder condition-map** - mixed medium, prose plus at least one table with moderators (change the *real* effect) and confounders (change the *observed* estimate) in separate columns. The adversarial harvest is written as a **separate, quarantined section** *after* the neutral map, with its seams made visible (where the counter-case breaks). Not a verdict-with-confidence (that is the Evaluative collapse) and not an axis-map of decisions (that is Synthetic).
- **Prerequisites:** None. Provenance-first is load-bearing (answer "where did these numbers come from?" before the cluster, per P2/run 002). Because the operator is unfamiliar, web-search leans substantively but every result is a *lead to verify*, never a citation.
- **Prune behavior:** Prune-as-prioritization (run 006), since the unfamiliar operator supplies no inline constraints. Watch for two prioritization signals that can diverge - stars vs. prune-prose; the prose tends to name the true sub-intent.
- **Answer passes split by sub-intent beat one wide pass, and the spine is reusable: attribution → moderation → identification.** Run 009 ran round 1 = *attribution* (confounders: is the observed gap real?), round 2 = *moderation* (moderators: what sets the real size and reach?), round 3 = *identification* (which of the above can the data actually tell apart?). Each pass sharpened the last and surfaced **cross-round** edges - era-moderator *aliasing* the diffusion-confounder (R2), and cessation *dissolving* that alias by re-parameterizing to a direct modern estimate (R3). For empirical effect-size seeds with a moderator/confounder spine, plan these three passes.
- **Opens:** *Evaluative* (how good is the underlying evidence?); *Applicative* (build a targeting rule from the moderators - who still benefits?); *Decision-oriented* (should context X act?); a moderator-focused round 2 if the starred cluster was confounder-heavy.
- **Demonstrated by:** [009-fluoridated-water-caries](../runs/009-fluoridated-water-caries.md).
- **Structural neighbor:** P2 (empirical, comparison-of-groups). **Adversarial-downstream neighbor:** P5 (predicted). **Evidence-role sibling:** P10 (Evidence + Evaluative, run 008) - same role lens, different engine-task, different destination for the provenance work.
- **Notes:** The moderator/confounder spine is *generative*, not just hygiene - the sharpest insight (a single variable, SES, landing on *both* columns at once) only appears if you refuse to collapse the two. The neutrality discipline (keep the engine-task neutral through divergence and the answer pass; quarantine the adversarial harvest to convergence) is the whole experiment. The honest tell that the map was built engine-task-first: the most claim-*favorable* evidence gets fair (even last) billing in the neutral map. Watch for **motivated conditionality** - the adversarial frame leaking early so the map cherry-picks weakening conditions; the run's antidote was to *name the design that defeats your strongest confounder* (here, fluoridation-cessation natural experiments) inside the neutral map.

### P10. Specific datum, role=Evidence, engine-task=Evaluative, downstream=Applicative, **familiar operator**
- **Shape:** A concrete, citable data point ("agency X reported N of Y with Z% having property P") presented as *Evidence*. Engine-task = Evaluative (assess the datum's strength, provenance, limitations, and reach *as a measurement*, not the truth of an underlying claim). Downstream = Applicative (carry findings into a real conversation). Operator is **familiar** with the domain.
- **Produces:** An **evidence-quality verdict with provenance and bounded reach** - high confidence in the number as a measurement, explicit limits on what it licenses, and a single **shippable, fully-warranted sentence** the operator can say out loud (carries the number, the reach limit, the mechanism, and the provisional-source caveat, and nothing more). Prose-dominant. The starred cluster lives in the Evidence-role triad (*Provenance*, *Quality-of-measurement*, *Reach-warrant*) - which is the run's answer to "does Evidence diverge differently than Claim?": yes, because a Claim run has no natural home for the reach category.
- **Prerequisites:** None. Provenance is load-bearing and answered in-cluster (not just first): identify a *subscribable* canonical source and at least one independent tracker for cross-checking. Web-search is appropriate but every number is a *lead to re-pull*, never a citation.
- **Prune behavior:** *Prune-as-prioritization* (strike-and-star), **even though the operator is familiar** - because Evaluative intent doesn't turn self-checks into inline constraints the way Decision-oriented/Assumption (P7) does. Familiarity alone does not produce prune-as-analytical-center; the intent has to invite it. (See engine-notes "Prune can be the analytical center... refined by run 008.")
- **Opens:** *Conditional/empirical* (fragility/baseline round - does one outbreak dominate the headline fraction?); *Decision-oriented* (what to advocate); *Adversarial* (is the datum being misused in either direction?); *Synthetic* (map the wider risk landscape). Severity/outcomes are a natural gateway - the count is silent on them.
- **Demonstrated by:** [008-cdc-measles-cases-2026](../runs/008-cdc-measles-cases-2026.md).
- **Evidence-role sibling:** P9 (Evidence + Conditional/empirical). Together, P9 and P10 show the Evidence role opens a provenance/quality/reach lens and the *engine-task* decides where it lands - a prerequisite (P9) vs. the destination (P10).
- **Notes:** New candidate meta-edge here - ***co-produces*** (the confirmation method partly generates the headline metric, so the metric is less independent than it looks; quote it as "the overwhelming majority," not as a hard statistic). Watch for **Evaluative-as-opinion collapse** - the Applicative downstream can pull the run toward a policy opinion instead of an evidence assessment; keep the verdict about the *datum*, not the topic.

---

## Meta-patterns (about sequences, not single runs)

### M1. Chain: P3 → P4 for design kickoff
- **Use when:** the operator's team needs to define stakeholders, hopes/fears, and assumptions for an under-specified design question.
- **Sequence:** P3 (axis-map) → P4 (stakeholder-map). Each consumes the prior by reference, in prose, in pre-flight.
- **Yields:** an axis map + stakeholder atlas with explicit notes on what the team can act on *now* (axes-independent rows) vs. what waits on a decision (rows that flip with axis choice).
- **Demonstrated by:** runs 003 → 004.
- **Notes:** The discipline that makes the chain auditable is the *named consumption* in pre-flight, not any shared artifact. Don't formalize until the prose links break.

---

## Predicted patterns (not yet demonstrated)

These are inferred from current engine-notes; treat as hypotheses.

### P5 (predicted). Definitional claim, role=Claim, intent=Adversarial
- **Shape:** Same as P1, but the operator wants to build the strongest reasoned argument *against* the claim.
- **Predicted to produce:** A steelman-then-counter structure with the seams visible (where the counter is strong, where it's weak).
- **Possible test:** rerun [001](../runs/001-truth-edges-of-attention.md)'s seed with intent=Adversarial. Compare which questions get starred and what shape the answer pass takes.

### P6 (predicted). Empirical claim, continued seed, intent=Applicative
- **Shape:** Same seed as a prior P2 run, but intent shifts from evaluation to "what should I or others actually do about this?"
- **Predicted to produce:** A short list of actionable factors with provenance back to the evaluation run.
- **Possible test:** continue [002](../runs/002-sleep-and-exam-scores.md) with intent=Applicative. Tests whether continued seeds with intent pivot work as well as fresh ones.

### P8 (predicted). Tightly-scoped seed, any intent, run-to-fullness
- **Shape:** A seed small enough that 1-2 answer rounds should saturate the graph.
- **Predicted to produce:** an opportunity to observe what "fullness" actually feels like (structural fullness + interpretive stability, per engine-notes).
- **Possible test:** pick something small and concrete - "should I bring an umbrella tomorrow?" or "is this commit message good?" - and run until the loop says it's done.

---

## Starter categories by intent

These are *starter* categories for the divergence step. The run is welcome to invent more or skip any.

- **Decision-oriented:** *Test-the-assumption*, *Conditions / boundaries*, *Evidence*, and **Decision-stakes probes** - questions about (a) cost of being wrong in each direction, (b) the threshold for "warranted enough," (c) the comparison set the assumption is being chosen against. Established across runs 005 and 006. Consider also prompting for *external/downstream value dimensions* (end-user impact, supply-chain impact of applying the wrong practice) - run 006 noticed these were absent from its value-vector framing; the decision-context tends to be team-facing and the value-vector defaults follow.
- **Stakeholder-map:** *Stakeholder probes*, *Hopes & fears probes*, *Power probes*. Coined across runs 003-004.
- **Synthetic / axis-mapping:** *Probe the terms*, *Test-the-assumption*, *Conditions / boundaries*, *Competing claims*.
- **Evaluative:** *Probe the terms*, *Evidence questions*, *Conditions / boundaries*, *Test-the-assumption*.
- **Interpretive:** *Probe the terms*, *Follows-from*, *Competing claims*, *Generative*.

---

## When to ignore the patterns

- The seed doesn't fit any of them, and you have a hunch the work matters anyway. Run it; the run teaches a new pattern.
- The pattern suggests a prerequisite you don't have time for, and the seed is exploratory. Skip the prerequisite; flag in pre-flight that you're doing so.
- A pattern's "opens" list looks wrong for your current situation. The list is descriptive, not prescriptive; what the run actually opens is what matters.
