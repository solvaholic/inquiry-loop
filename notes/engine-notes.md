# Engine notes

What we believe so far about how an inquiry-loop should behave. Sourced from manual runs in `runs/`. Each item is tagged with a confidence level:

- **[high]** - observed multiple times across runs, behavior was clear, design implication is concrete.
- **[medium]** - observed at least once with a clear mechanism; needs one more run to confirm.
- **[candidate]** - hypothesis worth testing, not yet supported by enough evidence.

Update this file at the end of each run that changes what we believe. Don't delete superseded items; mark them and move on.

---

## On the seed

### Intent belongs in the seed [high]
Without an intent, the same claim diverges in roughly the same way regardless of who's asking. But the *useful* questions - and the right *answer* cluster - depend heavily on what the operator wants to do with the claim.

Observed candidate intents:
- Understand what the speaker means to convey (interpretive)
- Learn the conditions under which the claim is true (conditional / empirical)
- Build a reasoned argument against the claim (adversarial)
- Decide whether to act on the claim (decision-oriented)
- Evaluate the claim as a piece of research (evaluative)
- Learn what else co-varies that might be actionable for the operator (applicative)
- *Synthetic* - map and synthesize relevant observations, assumptions, and questions (coined in run 003)
- *Stakeholder-map* - identify stakeholder groups, hopes/fears, and power types; flag where operator-available power intersects each group (coined in run 004)

This list isn't fixed and grows with each new intent the operator names. Runs 003 and 004 each added one. Don't lock the picker.

### Initial role still matters, but its locus-shifting effect is operator-expertise-mediated [medium]
Marking the seed as Claim vs. Evidence vs. Assumption vs. **Question** changed the question shape across runs. Tested so far:

- **Claim** (run 001): pulled toward *Follows-from* and *Competing claims*.
- **Question** (runs 003-004): pulled hard toward *Probe-the-terms* and *Test-the-assumption*; the loop wanted to interrogate the seed before answering it.
- **Assumption, experienced operator** (run 005): modest effect on the *shape* of divergence; **large effect on the locus of analytical work** - the prune carried it (see "Prune-as-analytical-center" below).
- **Assumption, less-familiar operator** (run 006): same role, same intent, **completely different locus**. The prune *filtered* and *prioritized* but did not supply analytical content; the answer pass had to carry the work and produced a *decidability-reframe + verdict-with-conditions* shape rather than 005's precondition-monitoring shape.
- **Claim, comparative-superlative, Synthetic engine-task** (run 007): role=Claim but the seed was a "X is the best lever" comparative superlative, which *implies* a normative question ("best for what value function, over what comparison set?"). Divergence resolved the role/intent mismatch with a new first move - *Implied-question surfacing* (turn the claim back into the question it implicitly answers) - and the answer pass produced a P3-style axis-map. So Claim-role does not force *Follows-from / Competing claims* when the claim is a disguised question; the implied-question move re-routes it to the Synthetic path.
- **Evidence, Conditional/empirical engine-task** (run 009): the Evidence lens pulled divergence toward *provenance / quality / reach* (a new question category, "Provenance, quality & reach"), but as a *prerequisite answered first* (run-002 discipline), not as the destination. The destination was the condition-space. Same role lens can front-load provenance without making it the output - the engine-task decides the center of gravity.
- **Evidence, Evaluative engine-task** (run 008): same Evidence lens, but here provenance / quality / reach was the *destination*, not a prerequisite. The starred cluster lived entirely in the invented *Provenance* / *Quality-of-measurement* / *Reach-warrant* categories, and the run's sharpest interaction (A1→A13 *co-produces*) is only reachable when the datum's *measurement pipeline* is a first-class object of inquiry - which is exactly what the Evidence role makes it. A Claim run (P2) would have starred confounders and effect-size instead.

**Evidence role, reconciled across runs 008 + 009 [medium]:** two Evidence runs now exist, and together they separate the role-effect from the intent-effect. The **role** opens a provenance/quality/reach lens that a Claim run lacks (a datum fans out into many candidate inferences of varying warrant; a claim is already pitched at one proposition). The **engine-task** decides where that lens *lands*: Conditional/empirical (009) makes provenance a *prerequisite* and the condition-space the destination; Evaluative (008) makes provenance/quality/reach *itself* the destination. So "does Evidence diverge differently than Claim?" resolves to **yes** - and the difference is real but intent-mediated, consistent with the operator-expertise-mediation finding for Assumption. Both runs invented convergent evidence-evaluation categories independently (see the category list), which is corroborating evidence that the lens is role-driven, not seed-specific.

**Resolution of the prior open question:** role=Assumption's locus-shifting is *operator-expertise-mediated*. Same role with familiar vs. unfamiliar operator produces different loci and different output shapes. The role provides the *opportunity* for prune-as-analytical-center; only an experienced operator *fills* it.

### Definitional vs. empirical vs. normative claims behave differently [high]
Run 001 (definitional) leaned on *follows-from* and *competing claims*. Run 002 (empirical) leaned on *conditions / boundaries* and *evidence questions*. Runs 003-004 (normative / design "how might we") leaned on *Probe the terms* and *Test-the-assumption*, and motivated new categories (*Stakeholder probes*, *Hopes & fears probes*, *Power probes*).

**Design implication:** the engine should *suggest* question categories, not impose a closed list. The template documents the categories observed so far but explicitly invites new ones.

---

## On divergence

### Question categories emerge from claim type; don't lock them down [high]
See above. The categories observed so far:

- *Probe the terms* (what must be true for this to even parse?)
- *Follows-from* (if true, then...)
- *Competing claims* (alternative framings or rival hypotheses)
- *Test-the-assumption* / *self-checks*
- *Conditions / boundaries* (when does this hold and when doesn't it?)
- *Evidence questions* (what would settle this?)
- *Generative* (what does this claim let us do?)
- *Stakeholder probes* (who is in the cast; who bears costs vs. reaps benefits; who is absent; who has authority) - coined in run 003
- *Hopes & fears probes* (per-stakeholder modal hopes, modal fears, structural mirroring between groups, legibility asymmetry) - coined in run 004
- *Power probes* (per-stakeholder power held over the team; team's available power per group; asymmetries; borrowable power via partnerships) - coined in run 004
- *Implied-question surfacing* (turn a Claim-role seed back into the normative question it implicitly answers) - coined in run 007, for comparative-superlative claims that hide a "best for what?" question.
- *Provenance / Quality-of-measurement / Reach-warrant* (the Evidence-role triad: where the datum came from and whether it's subscribable; how good it is *as a measurement*; what inference it licenses and where over-reach begins) - converged on independently by three runs: run 002 had a single provenance probe; run 007 promoted *Provenance* to a category for role=Claim; run 008 split it into the three-part triad for role=Evidence + Evaluative; run 009 folded it to "Provenance, quality & reach" for role=Evidence + Conditional. The independent convergence is itself evidence the triad is Evidence-role-driven, not seed-specific.

A run is welcome to invent new categories or skip ones that don't fit.

### Volume scales with claim type [medium]
Empirical claims generate more questions more easily than definitional ones. Normative claims generate the most and prune the hardest: runs 003 and 004 each kept ~47% of generated questions, vs. run 002's ~73%. The "quality gate matters more for empirical seeds" intuition was directionally right but underestimated normative seeds.

### Quality gate is at intake, not cleanup [candidate]
Pruning afterward feels wasteful and may not be enough - low-quality questions still pull the answer pass off-center even when starred out. Stronger filter at the moment of question generation would help. Run 003 tried "trim as I go" implicitly and didn't move the prune ratio. Candidate remains untested - the in-engine self-report on it was overconfident.

### Operator prune surfaces dependency structure [medium]
Run 003 produced prune notes like "(7) scales with (1)" and "(11) scales with (1), (7), (10)" - a dependency graph emerging from the prune. Run 004 produced a different pattern: questions deferred *to a future round* because they depend on outputs of *this* round (Q20-22 in 004).

Four distinct patterns to keep separate:
- **Intra-round dependency** (run 003): questions in the same round that scale with answers to other questions in the same round.
- **Inter-round dependency** (run 004): questions that can only be productively answered after a different round produces its outputs.
- **Prune-as-answer-generation** (run 005): the operator dispatches questions inline by answering them with constraints during the prune, rather than scheduling them for the answer pass. Requires operator expertise on the seed.
- **Prune-as-prioritization** (run 006): the operator can't supply analytical content (unfamiliar with the seed), but *can* signal which questions to invest attention in *now* vs. *later*. The prune contributes at the meta-level (which questions to answer first) rather than at the content level (what the answers are). Useful for scoping the answer-pass cluster. Run 009 reproduced this cleanly with an unfamiliar operator and surfaced a wrinkle: the operator gave *two* prioritization signals - stars and prune-prose - and they diverged slightly. The prose pull ("22 and 30 grab my attention") named the true sub-intent (attribution); the stars were a wider net. **Candidate: when prune stars and prune-prose disagree, the prose names the sub-intent; the stars scope the surrounding round.**
- **Prune-as-question-injection-into-interactions** (run 007): a fifth move distinct from strike/keep/star/add. The operator neither struck, kept-for-later, starred-for-the-cluster, nor added a new question - they *reassigned* an existing question (Q35, the operator's disclosed-bias probe) *out of* the answer-pass cluster and *into* the interactions section, as a cross-cutting stress test. The engine picked it up there. The prune can route a question to a non-default stage of the loop, not just include/exclude it.

The template should prompt for all four. The engine should *ask* for dependency notes rather than hope for them.

### The prune filters the question list, not the concept space [candidate]
Run 009 struck Q26 (absolute-vs-relative reduction) in the prune, but its content re-entered through the answer pass (A14's absolute/relative distinction and the adversarial harvest's point #4) because the cluster's sub-intent pulled it back. This is the *inverse* of the run-003 worry that "low-quality struck questions still pull the answer pass off-center" - here a *useful* struck question re-entered and improved the map. Lesson: striking a question removes it from the list, not from the concept space; if a sub-intent needs a struck question's content, it will resurface. Don't treat the prune as a content firewall.

### Prune can be the analytical center of the loop - but only with operator expertise [medium]
Run 005 (role=Assumption, intent=Decision-oriented, **experienced operator**) shifted the locus of analytical work from the answer pass to the prune itself. Operator prune notes on (5), (6), (11), (15), (16), (22), (23), (24), (25), and an unnumbered paragraph supplied the substantive constraints; the answer pass synthesized those constraints more than it generated independent content.

Run 006 (same role, same intent, **less-familiar operator**) did *not* reproduce this. Operator prune contributed at the meta-level (prune-as-prioritization) but supplied zero inline constraints. The answer pass carried the analytical weight and produced a different output shape (decidability-reframe).

**Resolved:** prune-as-analytical-center is an *operator-expertise effect*, not a role effect. The role provides the opportunity (Assumption invites discharging self-checks); only an operator who *already knows the answers* fills it.

**Refined by run 008 [medium]:** expertise is *necessary but not sufficient* - the **engine-task intent** also has to invite discharging self-checks. Run 008 had a *familiar* operator (measles epidemiology) but the prune was strike-and-star only, with no inline constraints - i.e. prune-as-prioritization, run 006's pattern, despite the expertise. The difference from run 005 is the intent: Decision-oriented on an Assumption *asks* the operator "should you keep acting on this?", which pulls held constraints out inline; Evaluative on Evidence asks "how good is this datum?", which the operator answers by *selecting* which quality questions matter, not by supplying the answers. So the fuller rule: **prune-as-analytical-center needs operator expertise AND an intent that turns self-checks into constraints (Decision-oriented/Assumption does; Evaluative/Evidence does not).**

**Why this matters:** in runs 001-004 the prune was primarily a *filter* on questions and a surface for *dependency notes*. Run 005 showed the prune can also be where the *substantive analytical work* happens when conditions are met: role=Assumption + experienced operator. Run 006 shows that *neither* alone is enough.

### Prune-time questions are themselves findings [medium]
Run 003's operator question "Can a net-bad output be a solution?" was added during the prune and did real work in the answer pass (A1's "net-good by definition" constraint). Run 004's bad-actor correction worked the same way. These are not the same shape as starred/struck questions; they constrain answers from outside the question set. Worth a dedicated slot in the template.

---

## On the answer pass

### Cluster by intent, not by category [high]
Run 001 answered across categories (1, 3, 5, 7) and the answers still produced interactions. Run 002 answered within a single intent (research-evaluation: Q5, Q12-14, Q20, Q22) and the interactions were sharper because the answers shared a goal.

**Working rule:** pick 3-5 questions that *all aim at the same intent*, then answer them as a cluster. Watch what reframes what.

**Extension [candidate], run 009:** clustering-by-intent also works at the *round* level. Run 009 split one empirical seed into three answer passes by *sub-intent* - round 1 = attribution (is the observed gap real? → confounders), round 2 = moderation (what sets the real size and reach? → moderators), round 3 = identification (which of the above can the data actually tell apart? → de-aliasing). Each pass sharpened the last *and* surfaced **cross-round** edges (round 2's era↔diffusion *aliasing*; round 3's *dissolves* and bounded-estimand result) that a single blurred pass would miss, because those edges only appear when a later-round node is set against an earlier-round node. Candidate rule: **for empirical effect-size seeds with a moderator/confounder spine, run attribution → moderation → identification as separate passes and watch the cross-round interactions.**

### Answers in a cluster reframe each other [high]
Observed in both runs. Not as in "supports / challenges" - more like "this answer changes what the previous answer means." This is the most interesting behavior the loop has produced so far, and the strongest argument that the engine has value beyond what PKM tools provide.

### Web-search output is a lead, not a citation [high]
Run 002 surfaced three plausible-looking meta-analysis citations from a single web-search call. The shape of the literature was correct; the specific DOIs need independent verification. The engine should treat search output as *something to check*, never as something to cite.

---

## On the graph (what we're not building yet, but watching for)

### Meta-edges between answers look first-class [medium]
Edges that have appeared in answers-talking-to-answers, across runs:

- *contextualizes* (this answer reframes what that one is about)
- *makes-central* (this answer turns a side-issue into the main concern)
- *deflates* (this answer reduces the weight of that one)
- *partially-supports* (this answer gives partial warrant to that one without settling it)
- *reframes* (this answer changes the *meaning* of a node, not just its truth value)
- *symmetrizes* [medium] - two answers describe the same move applied to opposite sides of a ledger and jointly recast the problem as two-sided. Run 003 (benefit-side ↔ cost-side consent); run 004 (hopes-mirror-fears across the stakeholder map). Two appearances on different cast shapes; promoted from candidate. Run 006 had a near-third (wrong-A vs. wrong-B in A25/A26: symmetric structure, asymmetric content) - flagged but not counted as a full appearance. Run 009 added two *new substrates*: the move landed on a single *variable* (SES as moderator ↑ vs. confounder ↓, A14/A18) and even *within a single node* (A22: selection-in inflates vs. migration-out deflates). The edge is not restricted to two-node-across-a-cast; it generalizes to any two-signed structure, including intra-node.
- *operationalizes* [medium] - one answer names *what to monitor or fill* to know whether another answer's criterion has been crossed (or to make it actionable). Run 005, twice in one cluster: A15 → A28 (preconditions operationalize the "warranted-enough" threshold); A28 → A29 (sub-checks operationalize the comparison set). Run 006, A27 → A3 (portfolio choices operationalize the value-vector framing). Run 009, A30 → Q31 (naming the design that defeats your strongest confounder operationalizes the abstract "stay neutral" self-check into a concrete step). Four appearances across three runs. The distinguishing feature is *converting a criterion into something monitorable or actionable*, which is different in kind from the meaning-change edges above.
- *constrains-the-decidability* [medium, was candidate] - one answer doesn't reframe another; it changes whether another *can be decided at all* without further slot-filling. Run 006, A3 → seed (without filling team/work-mix/objective slots, the seed has no truth value). Run 009, A5 → whole cluster (until the causal-vs-associational reading is fixed, "confounding biases the estimate" has no determinate target) and A15 → the seed's own 35/26 split (can't decide the *cause* of the primary-vs-permanent gap without fixing systemic-vs-topical mechanism + measurement window). Three sightings across two seeds; promoted candidate → medium. The distinguishing feature is the criterion is *decidability*, not meaning or weight.
- *aliases* [candidate] - two *different* nodes produce the *same observable signature*, so the current data cannot separate them; a *new design* is required to tell them apart. Distinct from *symmetrizes* (opposite ledger sides of one move) and from *constrains-the-decidability* (a single node's own truth value). Run 009: the era-attenuation *moderator* and the diffusion/migration *confounder* both yield "the measured effect declines over time" - one because the true effect shrank, the other because the control group got contaminated - and the time-series alone can't decide which. Ties directly to the diverge set's empirical questions (which asked exactly how to de-alias, via individual-level exposure data or a within-community design). One sighting; watch for a second before promoting. Note it often *disarms* a downstream argument built on the shared signature (here it blocks "effect declined over time → fluoride stopped working").
- *dissolves* [candidate] - one answer removes the *need* to decide between two other nodes (rather than deciding) by re-parameterizing to a directly-measurable quantity. Run 009 R3: cessation difference-in-differences doesn't pick era-vs-diffusion; it estimates the *modern effect directly*, making the historical-trend decomposition unnecessary. Instantiates the standing "decide one level up" candidate. One sighting.
- *co-produces* [candidate] - one answer reveals that another answer's headline *metric* is partly generated by its own *measurement method*, so the metric is less independent than it appears (it is partly the pipeline reporting on itself). Run 008: A1 established that in an outbreak, cases are confirmed *by epidemiologic linkage*; A13's headline "93% outbreak-associated" is then partly the same classification act viewed twice (linking a case to a cluster both confirms it and marks it outbreak-associated), so the 93% is not fully independent evidence *of* clustered transmission. Distinct from *deflates* (the answer survives - the transmission really is clustered, corroborated from a disjoint axis by A18's geography), from *reframes* (the meaning is stable), and from the decidability edges (decidability is fine; independence is the issue). The criterion is *metric independence*. Only reachable when a datum's measurement pipeline is a first-class object of inquiry - i.e. the Evidence role. One sighting; watch for a second on another datum-evaluation run.

**Candidate edge-family: decidability edges.** *constrains-the-decidability*, *aliases*, and *dissolves* all operate on whether/how a node can be *decided*, not on its meaning or weight - unlike the meaning-change edges above. Three operations: **block** (constrains - undecidable without slot-filling), **confuse** (aliases - two nodes, one signal), **bypass** (dissolves - re-parameterize so the decision is moot). Proposed as a distinct family in run 009; watch whether the trio recurs together on other empirical seeds. Corollary [candidate, run 009]: *identification rounds relocate rather than close the gap* - each de-aliasing design moves the identification problem (biomarkers: residence→source; cessation: trend→level) instead of eliminating it, so the honest output is a *bounded* estimand plus a statement of where the residual gap now lives.

These are **candidate vocabulary, not a fixed schema**. Future runs are welcome to add or rename. Resist locking this down until at least one run produces edges that don't fit any of these.

### Analyze representative, concrete examples [medium]
Run 003 starred a self-application question but didn't answer it; run 004 *did* run the method on a concrete instance (the run itself) and produced sharper findings as a result. The lesson is not "always self-apply" - it's that **abstract methodology claims gain confidence when checked against a concrete, representative example**. Use this when the run produces a general-sounding rule; pick one example and run the rule on it before promoting.

Why not bake "self-test" into the meta-edge vocabulary: it happened to fit two normative runs because they were *about* methodology. On non-methodology seeds, self-application is contrived. Keep the lesson; skip the edge.

### The interesting graph encodes compatibility between *interpretations*, not just between statements [candidate]
Operator's observation after run 001. Two runs is too few to confirm, but the meta-edges above all describe relationships between *interpretations* of statements, which is consistent.

### Fullness has two signals, not one [candidate]
- **Structural fullness:** new questions/answers mostly land on existing nodes (low net-new structure).
- **Interpretive stability:** existing nodes aren't being reframed by new answers.

Converge when both are high. If structural is high but interpretive is low, pause and reconcile - don't converge.

---

## On convergence and off-ramps

### The loop produces its own gateways [medium]
Run 002 surfaced an applicative intent that wasn't in the original four-way split. Run 003 surfaced "evaluate inquiry-loop against its own seed." Run 004 surfaced *value-flow / impact-trace* (per operator's Q28 reframe) and *Wardley-map* (per operator's Q27 note about what's actively changing).

**Design implication:** the engine should learn to *recognize and offer* these gateway intents at convergence, not just diverge further on the original claim. The gateways are often the bridge between "evaluate this thing" and "do something with it" - which is exactly the seam where inquiry-loop should hand off to other tools rather than try to own the next step.

### "Verdict" is sometimes the right output, sometimes not [high]
For an evaluative intent, a verdict-with-confidence is appropriate (run 002) - and when the seed is a *datum* under the Evidence role, that verdict becomes an evidence-quality assessment with provenance and bounded reach (run 008). For an interpretive intent, the output is a meaning-map (run 001). For a synthetic intent, an axis map (run 003; reused by run 007's comparative-superlative claim). For a stakeholder-map intent, a tabular atlas (run 004). For a decision-oriented intent on an Assumption with an *experienced* operator, a **confidence-and-risk assessment with precondition-monitoring tripwires** (run 005). For a decision-oriented intent on an Assumption with a *less-familiar* operator, a **decidability-reframe followed by a verdict-with-conditions** (run 006). For a conditional/empirical intent on an effect-size datum, a **moderator/confounder condition-map** (run 009). Nine runs, eight distinct output shapes (run 007 reused the axis-map). Output shape really does follow intent - and, in the Decision-oriented + Assumption case, also follows operator stance.

The run-005 shape (precondition-monitoring) is worth naming: the *confirm/disconfirm channel is the preconditions*, not the outputs of the assumption's action. Where attribution is impossible (complex systems, no single-factor causation), output-based evaluation corrodes the posture without producing reliable signal; precondition-based monitoring is the honest alternative.

The run-006 shape (decidability-reframe) is also worth naming: when the seed assumes commensurability or a binary that doesn't hold, the honest first move is to *dissolve the seed into a well-formed question* and only then render a verdict. The verdict is on the reframed question, not on the seed as stated. Watch for two failure modes: (a) **fake-P7** - borrowing precondition-monitoring vocabulary without the mechanism (preconditions that don't function as tripwires for *this* assumption); (b) skipping the decidability step and producing a confident-sounding verdict on a malformed question.

### Output *medium* may also follow intent [candidate]
Runs 001/002/003 produced prose-dominant outputs. Run 004 wanted tables - the cast × hopes × fears × power structure was genuinely matrix-shaped. One run is too few to be sure, but the lesson is to **let the answer pass pick its medium**, not just its shape.

### Constraints from prior runs are domain-specific; verify scope before re-applying [medium]
Run 004's pre-flight mis-applied run 003's "net-good by definition" constraint (which scoped *outputs*) to the stakeholder cast list (which must include the full supply chain including bad actors). Operator's prune caught it. The engine should treat prior-run constraints as *suggestions to check*, not facts to inherit, and explicitly name the scope when re-applying.

---

## On sequences of runs

### Cross-run consumption works without formalization [medium]
Run 004 consumed run 003's outputs by name (A1's three solution-readings, A5's cost decomposition, A17's coverage-ratio framing, A18's three regimes, A25's cost-bearer consent, and the proposed *symmetrizes* edge) directly in pre-flight. No schema, no database - just careful prose references. The result was sharper than either run alone.

**Working rule:** when a run depends on a prior run's findings, name them explicitly in pre-flight ("I am using X from run NNN; I am holding open Y from run NNN; I am not using Z because..."). The discipline is what makes the chain auditable, not the artifact format.

### Sequences of runs can do work a single run cannot [medium]
Operator's design workflow (003 → 004) is the clearest example: 003 produced axis-mapping, 004 produced stakeholder mapping, and the value lives in their interaction more than in either alone. Single runs are not the unit of useful output for non-trivial seeds.

### Special cases (load-bearing decisions during a run) earn explicit recording [candidate]
Run 004 resolved Q26 ("per-reading map vs parameterized map") with operator input mid-run: produce all three maps and extract stable-vs-flipping. That decision is methodology, not output. The candidate pattern: **"when stakeholders shift with a prior axis choice, produce per-axis maps and extract the stable-vs-flipping decomposition; don't try to parameterize."** Worth watching whether other "this shifts with X" situations want the same treatment.

### Trust-mediator-class findings deserve extra scrutiny [candidate]
Run 004 produced a strong, actionable claim (trust-mediators are the lever stakeholder) that sounds wise and is true on average but has specific failure modes (trust-mediators can themselves be entrenched gatekeepers). Findings shaped like *"if you can only do one thing, do X"* are exactly the ones an operator is most likely to ship without challenge. The engine should flag them as **high-confidence-looking, push-back-recommended** rather than as conclusions.

### Watch: Decision-oriented runs may default to internal/team-facing value dimensions [candidate]
Run 006's A3 value-dimensions table covered defect detection, knowledge transfer, throughput, onboarding, schedule flexibility - all internal/team-facing. End-user impact, supply-chain impact, and downstream consequences of *applying the wrong practice* were absent from the value-vector framing. The operator flagged it: if the same assumption were re-run, looking for user and supply-chain impacts of applying wrong practices would broaden the answer. One instance; flagging because it's plausibly a systematic narrowing in Decision-oriented runs (the operator's decision-context is team-facing, so the value-vector defaults to team-facing too). Worth watching whether Decision-oriented runs in general under-weight external/downstream value dimensions, and whether the engine should prompt for them in pre-flight.

### Promoted: "decide one level up" is a recurring engine move [medium, was candidate]
Run 006's A18 pushed the decision upstream (review-vs-pair → tests/CI/types dominate → upstream design dominates that). Run 007 gave the third explicit named sighting: A28 scoped one level up from the seed's implicit "within support" frame, and A28 → A7 → A4 formed a nested-scope chain that resolved the comparative-superlative. Run 009's *dissolves* edge (A24 cessation) is a fourth instance - it decides the level we care about (the modern effect) instead of the level we were stuck on (decompose the historical trend). Similar moves were also visible in 003 (the framing question contains decisions that have to be made first) and 005 (preconditions are upstream of the action). Promoted candidate → medium: four named sightings across distinct seeds and intents. **Watch next:** whether the move is *always* available (i.e. an engine tic) or only fires when the seed's stated level is genuinely downstream of a decision that dominates it.

---

## Open questions for runs 007+

- ~~Does varying the initial role to *Evidence* reshape divergence in another distinct way?~~ **Resolved by runs 009 + 008: yes, and the difference is intent-mediated.** Both Evidence runs opened a provenance/quality/reach lens a Claim run lacks; the engine-task decided where it landed - a *prerequisite* under Conditional/empirical (009), the *destination* under Evaluative (008). See "Evidence role, reconciled across runs 008 + 009 [medium]." Follow-on still open: does Evidence + *Applicative-as-engine-task* (not just as downstream purpose) relocate the provenance work a third way?
- ~~Does prune-as-analytical-center hold for Assumption-role runs with a less-familiar operator?~~ **Resolved by run 006: no.** It's an operator-expertise effect. **Sharpened by run 008:** expertise is necessary but not sufficient - the intent must also invite discharging self-checks. Run 008 had a *familiar* operator but Evaluative intent produced prune-as-prioritization, not prune-as-analytical-center. Follow-on: which other role+intent combos turn self-checks into inline constraints, and is "Decision-oriented" the load-bearing feature or is it "Assumption"?
- Do Decision-oriented runs systematically under-weight external/downstream value dimensions? Run 006's A3 hinted at this; one instance is not enough.
- Does the quality-gate-at-intake idea work, or does it suppress useful surprising questions? Runs 003, 005, 006 each tried it implicitly; none moved the prune ratio decisively. Run 009 adds a twist: a *struck* question's content re-entered usefully via the cluster's sub-intent, so intake-filtering may be less lossy than feared (the concept survives even when the question is cut).
- Do the meta-edges generalize beyond the current candidates? *Symmetrizes* and *operationalizes* are medium; *constrains-the-decidability* promoted to medium by run 009 (3 sightings). *Symmetrizes* now has intra-node and single-variable substrates (run 009). Candidate edges from run 009 - ***aliases*** and ***dissolves*** - proposed together as a **decidability-edge family** (block/confuse/bypass). New candidate edge from run 008 - ***co-produces*** (a metric is partly generated by its own measurement method, so it's less independent than it looks) - is *not* a decidability edge; its criterion is *metric independence*, and it appears to be Evidence-role-specific. Watch for second sightings of all three.
- New [candidate] from run 009: **round-level clustering** - splitting a moderator/confounder seed into attribution → moderation → identification passes surfaces cross-round edges a single pass misses. One instance (three passes).
- New [candidate] from run 009: **identification rounds relocate rather than close the gap** - de-aliasing designs move the identification problem instead of eliminating it; honest output is a bounded estimand plus where the residual gap now lives.
- New [candidate] from run 009: when prune *stars* and prune-*prose* diverge, the prose names the true sub-intent. One instance; watch for a second.
- New prune shape from run 007: **prune-as-question-injection-into-interactions** (reassign a question from the answer-pass cluster into the interactions section). One instance; is this a general fifth prune move or specific to disclosed-bias probes?
- Can the engine *detect* the gateway-intent moment in-run, or does it only show up in retrospect?
- What does "fullness" actually feel like in practice? Nine runs in, we've never reached it.
- Is *output medium follows intent* real? Run 004 (tables) and run 009 (prose + moderator/confounder table) both produced matrix-shaped output when the content was matrix-shaped - two instances now, both intent-driven.
- ~~Is "decide one level up" a recurring engine behavior worth naming?~~ **Promoted to [medium] (four sightings: 006, 007, 009, plus 003/005 in spirit).** Open follow-on: is it an ever-available engine tic, or does it only fire when the seed's stated level is genuinely downstream of a dominating decision?
