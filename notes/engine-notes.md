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

### Initial role still matters [medium]
Marking the seed as Claim vs. Evidence vs. Assumption vs. **Question** changed the question shape in runs 001 (Claim) and 003-004 (Question). Question-as-role pulls hard toward *Probe the terms* and *Test-the-assumption* - the loop wants to interrogate the seed before answering it. Engine-notes open question #1 from earlier is partly answered: **role matters at least as much as intent for shaping divergence**, and Question vs. Claim is a stronger contrast than originally guessed. Evidence and Assumption roles still untested.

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

A run is welcome to invent new categories or skip ones that don't fit.

### Volume scales with claim type [medium]
Empirical claims generate more questions more easily than definitional ones. Normative claims generate the most and prune the hardest: runs 003 and 004 each kept ~47% of generated questions, vs. run 002's ~73%. The "quality gate matters more for empirical seeds" intuition was directionally right but underestimated normative seeds.

### Quality gate is at intake, not cleanup [candidate]
Pruning afterward feels wasteful and may not be enough - low-quality questions still pull the answer pass off-center even when starred out. Stronger filter at the moment of question generation would help. Run 003 tried "trim as I go" implicitly and didn't move the prune ratio. Candidate remains untested - the in-engine self-report on it was overconfident.

### Operator prune surfaces dependency structure [medium]
Run 003 produced prune notes like "(7) scales with (1)" and "(11) scales with (1), (7), (10)" - a dependency graph emerging from the prune. Run 004 produced a different pattern: questions deferred *to a future round* because they depend on outputs of *this* round (Q20-22 in 004).

Two distinct patterns to keep separate:
- **Intra-round dependency** (run 003): questions in the same round that scale with answers to other questions in the same round.
- **Inter-round dependency** (run 004): questions that can only be productively answered after a different round produces its outputs.

The template should prompt for both. The engine should *ask* for dependency notes rather than hope for them.

### Prune-time questions are themselves findings [medium]
Run 003's operator question "Can a net-bad output be a solution?" was added during the prune and did real work in the answer pass (A1's "net-good by definition" constraint). Run 004's bad-actor correction worked the same way. These are not the same shape as starred/struck questions; they constrain answers from outside the question set. Worth a dedicated slot in the template.

---

## On the answer pass

### Cluster by intent, not by category [high]
Run 001 answered across categories (1, 3, 5, 7) and the answers still produced interactions. Run 002 answered within a single intent (research-evaluation: Q5, Q12-14, Q20, Q22) and the interactions were sharper because the answers shared a goal.

**Working rule:** pick 3-5 questions that *all aim at the same intent*, then answer them as a cluster. Watch what reframes what.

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
- *symmetrizes* [medium] - two answers describe the same move applied to opposite sides of a ledger and jointly recast the problem as two-sided. Run 003 (benefit-side ↔ cost-side consent); run 004 (hopes-mirror-fears across the stakeholder map). Two appearances on different cast shapes; promoted from candidate.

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
For an evaluative intent, a verdict-with-confidence is appropriate (run 002). For an interpretive intent, the output is a meaning-map (run 001). For a synthetic intent, an axis map (run 003). For a stakeholder-map intent, a tabular atlas (run 004). Four runs, four different output shapes. Upgraded from [medium]: output shape really does follow intent.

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

---

## Open questions for runs 005+

- Does varying the initial role to *Evidence* or *Assumption* (still untested) reshape divergence as much as Claim and Question did?
- Does the quality-gate-at-intake idea work, or does it suppress useful surprising questions? Run 003's implicit attempt didn't move the prune ratio.
- Do the meta-edges generalize beyond the six current candidates? *Symmetrizes* survived two runs; the others have one each from runs 001/002 and want a second observation.
- Can the engine *detect* the gateway-intent moment in-run, or does it only show up in retrospect?
- What does "fullness" actually feel like in practice? Four runs in, we've never reached it.
- Is *output medium follows intent* real, or did stakeholder-map happen to be tabular for unrelated reasons?
