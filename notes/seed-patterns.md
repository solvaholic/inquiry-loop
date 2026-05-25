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

### P4. Continued seed, intent=Stakeholder-map, consuming a prior Synthetic run
- **Shape:** Same seed as a prior P3 run, but the intent shifts to mapping the cast, hopes/fears, and power dynamics.
- **Produces:** A tabular atlas - cast list(s) (often one per upstream axis), role-structure overlay (beneficiary / cost-bearer / decider), hopes/fears table, power-asymmetry table.
- **Prerequisites:** **A prior P3 (Synthetic) run on the same seed.** Without it, this run will re-litigate the axes instead of mapping stakeholders.
- **Opens:** Power-intersection round (which stakeholders does the team's available power actually reach?); *Wardley-map* (what's actively changing?); *Value-flow / impact-trace* (how does value reach end users, and at what cost?); *Self-application* (run the method on the producer of the analysis).
- **Demonstrated by:** [004-genai-stakeholder-map](../runs/004-genai-stakeholder-map.md).
- **Notes:** This run wanted *tables*, not prose - output medium followed intent. Bad-actor stakeholders belong in the map even when they're excluded from the *legitimate-solution* cast; the stakeholder map is usually wider than the solution map. Constraints from the prior run don't auto-transfer; verify scope before re-applying.

### P7. Working assumption, role=Assumption, intent=Decision-oriented
- **Shape:** A working assumption the operator is acting on (or seeing others act on), and wants to decide whether to keep acting on. Role=Assumption. Intent=Decision-oriented.
- **Produces:** A confidence-and-risk assessment of the assumption, with **precondition-based monitoring tripwires** rather than output-based evaluation. The verdict is operational ("warranted while these preconditions hold; switch posture when a tripwire flips"), not epistemic.
- **Prerequisites:** None for the run itself. **Operator familiarity with the assumption matters** - see Variant note below.
- **Opens:** *Diagnostic / monitoring* (design concrete tripwires for the specific context); *Applicative* (act on the verdict); empirical sweep on the relevant literature (treat as leads); concrete-example follow-on (run the framework on a real episode the operator has lived through).
- **Demonstrated by:** [005-indirect-change-via-leverage](../runs/005-indirect-change-via-leverage.md).
- **Notes:** Where attribution is impossible (complex systems, no single-factor causation), output-based evaluation can't produce reliable signal; preconditions are the honest channel. Watch for two failure modes: (a) drift to P3-style axis-map because the seed has loaded terms, (b) drift to P2-style verdict because Decision-oriented sounds like Evaluative. Both would be findings.

### P7-variant (open). Same shape, *less-familiar* operator
- **Shape:** Same as P7, but the operator is *not* deeply familiar with the assumption (e.g., they're testing an assumption they're considering adopting, or one they encounter in others' work).
- **Predicted to produce:** Similar output shape, but with substantially more work in the answer pass and less in the prune. The prune-as-analytical-center pattern from run 005 may not transfer; the operator can't dispatch self-checks inline if they don't already know the answers.
- **Why this matters:** distinguishes whether P7's strengths are a *role effect* (Assumption + Decision-oriented mechanically produces a useful shape) or an *operator-expertise effect* (an experienced operator on familiar territory produces the shape; the role/intent just makes it convenient). The answer changes how much P7 generalizes.
- **Possible test:** pick an assumption you've seen but don't hold (or hold weakly), and run P7 on it.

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

- **Decision-oriented:** *Test-the-assumption*, *Conditions / boundaries*, *Evidence*, and **Decision-stakes probes** - questions about (a) cost of being wrong in each direction, (b) the threshold for "warranted enough," (c) the comparison set the assumption is being chosen against. Coined in run 005.
- **Stakeholder-map:** *Stakeholder probes*, *Hopes & fears probes*, *Power probes*. Coined across runs 003-004.
- **Synthetic / axis-mapping:** *Probe the terms*, *Test-the-assumption*, *Conditions / boundaries*, *Competing claims*.
- **Evaluative:** *Probe the terms*, *Evidence questions*, *Conditions / boundaries*, *Test-the-assumption*.
- **Interpretive:** *Probe the terms*, *Follows-from*, *Competing claims*, *Generative*.

---

## When to ignore the patterns

- The seed doesn't fit any of them, and you have a hunch the work matters anyway. Run it; the run teaches a new pattern.
- The pattern suggests a prerequisite you don't have time for, and the seed is exploratory. Skip the prerequisite; flag in pre-flight that you're doing so.
- A pattern's "opens" list looks wrong for your current situation. The list is descriptive, not prescriptive; what the run actually opens is what matters.
