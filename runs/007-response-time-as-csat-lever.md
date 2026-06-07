# Run 007 - "response-time-as-csat-lever"

- **Date:** 2026-05-29
- **Operator:** @solvaholic
- **Engine:** Claude Opus 4.7 (via GitHub Copilot CLI)

## Seed
- **Statement:** When a customer support team wants to increase customer satisfaction, the best lever they have is: Reduce initial response time.
- **Initial role:** Claim. (Note: the claim form is partially hiding a normative question - "what is the best lever?" - with an answer already supplied. Worth surfacing in divergence.)
- **Engine-task intent:** Synthetic - map the assumptions, axes, terms, and stakes hiding in the claim so it becomes well-formed enough to reason about.
- **Downstream purpose:** None stated yet. Operator wants the synthetic run to surface axes before committing to a downstream use. Likely follow-on intents: adversarial (test the claim against the contexts where it appears to fail) and/or decision-oriented (per-context: when is this the right lever?).
- **Operator stance toward the seed:** Familiar, with acknowledged bias. Operator holds a strong prior that the claim is false for complex or long-running tickets and is actively working to suppress it while reasoning about which contexts matter.
- **Why this seed:** The claim circulates widely in CX advice. Operator suspects it is highly context-dependent (e.g., true for ~80% of a support org's work, harmful for the other ~20%) and wants axes that make the reasoning legible - both to follow the recommendation when it is appropriate and to recognize when to push back.

## Pre-flight notes (from engine)

This run was seeded via a locally defined agent skill that interviews the operator and fills in pre-flight before the loop begins. Verify the notes below still read right before diverging.

### Claim type and shape
Comparative-superlative claim ("the best lever") with an aggregating subject ("a customer support team") and an operationalization-ambiguous object ("reduce initial response time"). Three terms each carry significant work the surface form hides. Expect divergence to concentrate on *Probe the terms* and *Test-the-assumption*.

### Pattern match (from `notes/seed-patterns.md`)
**Closest match: P3 (Normative question, role=Question, intent=Synthetic).** Off-pattern in one way: the canonical P3 is role=Question; this seed is role=Claim. The claim form supplies an answer to an implied normative question ("what is the best lever?"). Expect that mismatch itself to be productive - divergence should surface the implied question, and the axis-map should make the question well-formed enough that the answer becomes testable rather than asserted.

### Engine-notes beliefs I am leaning on
- **"Intent belongs in the seed [high]"** - synthetic is the engine-task; downstream purpose is left open. Per the run 007 intent-split hypothesis, surfacing gateway intents as the run progresses is a first-class job, not a side effect.
- **"Definitional vs. empirical vs. normative claims behave differently [high]"** - this seed has empirical surface (response time measurements exist) but normative core ("best lever" implies a ranking under a value function). Expect the answer pass to behave normatively even if the literature is empirical.
- **"Question categories emerge from claim type; don't lock them down [high]"** - operator's bias-disclosure points at a category I should *not* coin in advance: "Context-where-the-claim-inverts." Let it emerge naturally if it does.
- **"Initial role still matters [medium]"** - Claim role typically pulls toward *Follows-from* and *Competing claims*. This seed's comparative-superlative structure may also pull toward *Probe the terms* the way a Question would. Watching.
- **"Operator prune surfaces dependency structure [medium]"** - P3 prune notes typically describe inter-question dependencies. Expect operator's prune to do this *plus* explicitly tag where the disclosed bias lives, so the axes that intersect that bias get extra scrutiny rather than under-scrutiny.

### Borrowed from prior runs
- **Run 003's axis-map shape** - the output medium (prose + structured bullets, one section per axis, with the decisions each axis forces). Borrowing the shape; not borrowing 003's domain content.
- **Run 006's "decide one level up" watch [candidate]** - if the run pushes the decision upstream ("the question is not which lever, it's whether 'best lever' is even the right framing"), flag it as a third sighting of that move.
- **Run 006's external/downstream value dimensions watch [candidate]** - explicitly check whether the value-vector framing includes customers (downstream), agents (internal), and the support org's broader business (upstream). The seed's "customer satisfaction" anchors the value framing externally - this is the right run to test whether the candidate watch was a 006-specific artifact or a real bias.
- **Not borrowing** any substantive constraints from prior runs; the domain is new.

### Predicted output shape
**Axis-map (prose + structured bullets), 5-8 axes.** Each axis names a decision the operator (or anyone evaluating the claim) must commit to before the claim is well-formed. Likely candidate axes the divergence may produce (engine should not force these; listed so the engine can check itself):

- *Whose satisfaction* - end-customer, agent, manager, business. (CSAT typically means customer, but the claim is being acted on by agents and managers whose incentives may diverge.)
- *Which response* - first human response, first automated acknowledgment, first substantive response. The "initial" in "initial response time" is doing a lot of work.
- *Ticket species* - simple/transactional, complex, long-running, escalated, regulated. Operator's disclosed prior lives on this axis.
- *Measurement of CSAT* - post-resolution survey, NPS, retention, churn, complaint rates. Different measurements respond to different levers.
- *Comparison set* - "best" relative to what? Resolution quality, knowledge-base improvements, proactive outreach, product fixes, agent training, staffing levels.
- *Timescale* - per-interaction, per-quarter, per-customer-lifetime. Short-loop wins may trade off against long-loop trust.
- *Org maturity / baseline* - reducing response time from 24h to 2h vs. from 30min to 5min. Marginal value of the lever almost certainly diminishes.
- *Cost structure of the lever* - staffing, automation, triage routing, business-hours expansion. "Best lever" must net of cost to be a real claim.

### Predicted output medium
Prose-dominant with structured bullets per axis. A table may appear if axes turn out to interact (e.g., ticket species × measurement of CSAT). Do not force a table.

### Gateway intents I expect to surface
- *Adversarial* - operator's disclosed prior wants this; the axes that intersect ticket-complexity will likely invite a follow-on adversarial run.
- *Decision-oriented (per context)* - "given my context's position on these axes, is the lever warranted?" This is operator stance = familiar territory, so a follow-on would be P7-shaped.
- *Stakeholder-map (M1 chain)* - whose CSAT vs. whose cost-to-deliver. The seed has multiple cast members (customer, agent, manager, business) whose interests do not align on this lever.
- *Empirical sweep* - the CX literature is substantial; treat as leads, not citations.

### Failure modes to flag explicitly
- **Drift to P2-style verdict.** The CX literature is heavy with response-time correlations. The engine may be tempted to answer the comparative-superlative claim with citations. *Resist*: the synthetic job is to surface the axes, not to settle the claim. If the answer pass starts rendering a verdict, that is a finding (about how empirical-surface claims tempt P2 drift in synthetic runs) and should be named as one, not laundered.
- **Fake-axis-map.** Listing eight axes that are really restatements of "context matters" rather than distinct decisions the operator must commit to. The test: each axis should name a *choice* with at least two plausible positions and a consequence for how the claim should be evaluated.
- **Suppressing operator bias too aggressively.** The operator disclosed a prior; the run should make space for it as a constraint to test, not pretend it does not exist. If the axis-map omits the dimension where the operator's prior lives (ticket complexity / duration), that is a flag, not a strength.
- **Under-weighting external/downstream value dimensions.** Per run 006's candidate watch. The seed makes this less likely than 006 (customer is in the seed), but the lever - response time - is a team-side action. Check whether the value-vector includes the customer's actual satisfaction mechanism (not just response-time-as-proxy-for-satisfaction).

### Quality gate for this run
What would make this run *worth doing* vs. wasted:

1. **Names at least one axis the operator had not thought of.** Operator's bias disclosure already names one (ticket complexity / duration); the run earns its keep by surfacing at least one more that genuinely shifts how the claim should be reasoned about.
2. **Context that helps the operator trust and follow the recommendation when it is asserted, and recognize when to push back.** Concretely: the axis-map should let the operator look at a specific support context and say "in this context, the lever is/isn't warranted" with reasoning that is legible to a colleague.

(Two criteria, not three. Per operator.)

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

## Interactions between answers
The thing to watch for: how does each answer *reframe, deflate, support, contextualize, or change the meaning of* the other answers? Free-form.

## Convergence / verdict
Match the output shape to the intent. For synthetic: axis map.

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
