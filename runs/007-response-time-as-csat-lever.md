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

Questions are numbered sequentially across categories so prune notes can reference them.

### Probe the terms (what must be true for this to even parse?)
1. What does "initial response time" measure - time to first automated acknowledgment, time to first human touch, or time to first substantive (non-templated) reply? These three have different operational costs and different CSAT signatures.
❌ 2. When does the clock start? Customer-perceived send time, queue-receipt time, business-hours-adjusted time, or after-routing time? Each definition implies a different lever.
❌ 3. What counts as "a customer support team"? A frontline queue, a tiered org, a single embedded specialist? The aggregating subject hides whether the claim is about a *team's* lever or a *system's* lever.
* 4. What is the implied value function behind "best"? Best in expected CSAT delta per unit effort? Per dollar? Per quarter? Best in *worst-case* CSAT (downside protection) vs. best in *mean* CSAT? These rank different levers first.
5. What CSAT instrument is "satisfaction" being measured by - post-resolution CSAT, NPS, CES (effort), churn, complaint rate, qualitative? Each instrument has different sensitivity to response time.

### Implied-question surfacing (new this run - see "New categories" below)
6. What is the normative question the claim is answering, stated as a question? ("Of the levers available to a support team to move CSAT, which gives the largest return?") Restating the implied question makes the claim's commitments testable.
* 7. Who would have to be in the room to make the comparative-superlative claim well-formed? (i.e., what comparison set of levers is being implicitly ranked over?)
❌ 8. The claim form supplies an answer; what is the answer foreclosing? What would the run look like if the seed were instead "what is the best CSAT lever?" with no answer supplied - what wouldn't make it onto the axis-map?

### Provenance (new this run - see "New categories")
9. Where does this claim originate in the CX literature - vendor whitepapers (which sell response-time tooling), academic service-recovery research, internal benchmarking by a specific platform, or operator folklore? Provenance constrains what the claim was originally optimized for.
❌ 10. The CX literature contains strong response-time/CSAT correlations. Are these causal, or are they confounded by ticket-mix (simple tickets close faster *and* score higher) and by survey-mechanic selection (resolved-quickly tickets are more likely to receive a survey response)?

### Follows-from (if true, then...)
❌ 11. If reducing initial response time is the best lever, then a team that has already minimized response time should see diminishing or zero CSAT gains from further reduction. Is that what mature teams report?
12. If true, then the lever should dominate across ticket types. Does it? Or does the lever's marginal CSAT return invert (go negative) for some ticket species?
13. If true, then teams that increase response time deliberately (e.g., to allow a more thorough first reply) should see CSAT drop. Has anyone tested this with a controlled trade-off?
❌ 14. If true, then channel choice should follow: synchronous channels (chat, phone) should dominate, and async channels (email, ticket) should be downweighted. Is that the actual recommendation, or do CX orgs hold the claim *and* keep async channels?

### Conditions / boundaries (when does this hold and when doesn't it?)
❌ 15. How does the lever's marginal value depend on the current baseline? (Going from 24h to 2h vs. 30min to 5min - the curve is almost certainly non-linear, possibly with a knee.)
❌ 16. How does it depend on customer expectation calibration? CSAT is partly *response time relative to promised SLA*; a slow response that beats the SLA may outscore a fast response that underperforms a stricter SLA.
17. How does it depend on whether the contact is the *first* in a thread vs. a follow-up in a long-running ticket? "Initial" response time per *ticket* and per *touch* are different measurements and likely diverge by ticket species.
18. How does it depend on the customer's emotional state at contact? A panicked customer may need fast acknowledgment-then-substance; a frustrated repeat-contact customer may experience a fast templated reply as dismissive.
❌ 19. How does it depend on channel? On chat, "initial response time" of 30s is expected; on email, 4h. The same lever in seconds means different things across channels.
20. How does it depend on whether the ticket is the customer's *first* contact about an issue vs. a repeat / escalation? Service-recovery research suggests recovery from a *failed* prior interaction has different lever-rankings than first-contact resolution.
21. How does it depend on B2B vs. B2C, and on relationship density (transactional vs. account-managed)? Enterprise customers with named CSMs may absorb long response times if the response is high-quality and relationship trust is high.

### Evidence questions (what would settle this?)
❌ 22. What would a within-team A/B test of response-time reduction (holding response *quality* constant) show, segmented by ticket species? Has anyone published one?
❌ 23. What does response-time elasticity of CSAT look like at different baselines? If the curve has a knee, where is it?
24. What do counter-cases in the literature look like - documented cases where reducing initial response time did *not* improve CSAT, or made it worse? Are these dismissed as anomalies or treated as boundary conditions?
* 25. What does the second-order evidence say - does optimizing for response time degrade response quality, agent retention, or first-contact resolution rate, with downstream CSAT cost?

### Competing / nuanced claims
❌ 26. Competing claim A: the best lever is *first-contact resolution* (resolve in one touch, even if the first touch takes longer). FCR research has its own correlation-with-CSAT body of evidence.
❌ 27. Competing claim B: the best lever is *expectation calibration* (set an honest SLA and meet it), making absolute response time secondary.
* 28. Competing claim C: the best lever is *removing the need to contact support at all* (self-service, product fixes, proactive outreach). This shifts the question from "best lever within the support function" to "best lever for customer satisfaction with the product, of which support is one channel."
29. Competing claim D: there is no single best lever; the best lever is *whichever lever your current bottleneck names*. Different teams at different maturity levels have different binding constraints.
❌ 30. Nuanced version: "reducing *unjustified* initial response time" (slowness that has no quality justification) is the best lever; reducing response time that buys quality is harmful. This recasts the claim as being about waste, not speed.

### Test-the-assumption / self-checks
31. Does the claim assume CSAT is a single scalar? If CSAT is actually a vector (speed + accuracy + empathy + outcome), levers rank differently per component, and "best" needs an aggregation rule.
32. Does the claim assume the lever's *cost* is fixed or zero? Reducing response time by 50% may cost 2x headcount; net CSAT-per-dollar may favor a different lever.
❌ 33. Does the claim treat response time as an action the *team* can take? Some response-time gains require tooling, staffing, or org changes outside the team's authority - in which case "best lever" is misnamed (it is best *available to someone else*).
❌ 34. Does the claim assume the customer's CSAT-driving experience is the *response*, when for some ticket species it is the *resolution*? The lever measures the wrong moment for those species.
35. Self-check on operator bias: the operator's prior is that the claim inverts for complex / long-running tickets. Which axes here, if answered honestly, would *defeat* that prior rather than confirm it? Name them so the answer pass can stress-test them.

### Generative (what does this claim let us do?)
❌ 36. If the claim is provisionally accepted, what concrete decisions does it license that the team would otherwise hesitate on? (Investing in routing automation, autoresponders, queue staffing schedules.) Naming these makes the claim's *useful* range visible separately from its *true* range.
* 37. What does the axis-map enable that a verdict would not? Specifically: lets a colleague look at one specific support context, locate it on each axis, and read off whether the lever is warranted - without re-litigating the claim.
38. What does taking the claim seriously *foreclose*? If a team commits to response time as the headline metric, what other levers atrophy because they don't show up on the dashboard?

### New categories invented this run
- *Implied-question surfacing*: questions that surface the normative question a Claim-role seed is implicitly answering. Earned its keep here because the role=Claim / implied-question mismatch was flagged in pre-flight as something divergence should not smooth over. Likely useful for any comparative-superlative claim in role=Claim.
- *Provenance*: questions about where the claim originates and what value function its source was optimizing. Borrowed in spirit from P2 (run 002, where provenance was "unusually load-bearing"); applied here because the comparative-superlative claim has empirical surface that invites unexamined citation-borrowing.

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

- When pruning questions I tried to ❌ questions that I would be unable to make use of the answers to
- Love the Pass 2 prompt here. Any partial answers I hold are definitely not hard facts.
- Pass 3 - Didn't spot any hard dependencies
- Pass 4 - *'d 5 questions I expect to build actionable outputs
- I really want to see 35 answered, seems less generalizable (and its answer should appear in other questions, anyway, I think)
- Pass 5 - Some questions you listed I hadn't thought of, but none new from me

## Answer pass - Round 1

**Cluster:** Q4, Q7, Q25, Q28, Q37.
**Why this cluster:** all five aim at the same sub-intent - make the claim well-formed enough that a colleague can *use* it. Q4 names the value function, Q7 names the comparison set, Q28 names the scope, Q25 names the costs the seed leaves out, and Q37 names the reading protocol that turns the axis-map into a routing tool. Q35 (operator-bias stress test) is answered cross-cutting in *Interactions*, per the operator's prune note.

### A4 - The value function behind "best"

"Best" is doing at least four kinds of work, and the claim collapses them:

- **Per-effort mean CSAT.** Response time wins convincingly here in most orgs' short-term math. Cheap to move if the baseline is high; instrumentable; the aggregate curve almost always slopes the right way.
- **Per-dollar CSAT.** Weaker case. Reducing response time from 24h to 2h often costs headcount that competing levers (better routing, self-service, KB) recoup faster per dollar.
- **Per-customer-lifetime CSAT.** Weakest case. Retention and churn track *outcomes* and *trust*, which correlate with response time but are not dominated by it once response time is inside expectation.
- **Worst-case / tail-protection CSAT.** Response time is often the wrong lever here. The severely-dissatisfied tail is disproportionately complex tickets whose root cause is not speed.

"Best lever" without a value function named is not a testable claim; it's a rhetorical shortcut that quietly defaults to per-effort mean CSAT. The axis-map has to force the choice.

### A7 - The comparison set the ranking is over

To make the superlative parse, someone has to name the inventory being ranked. Common CX levers:

response time · resolution time · first-contact resolution · response quality/accuracy · empathy and tone · SLA calibration and expectation-setting · proactive outreach · self-service and deflection · product fixes · staffing and coverage · routing and triage · agent training · tooling and automation

The claim is comparing across at least two implicit cuts of this inventory:

1. **Levers inside the support function's authority** (response time, quality, FCR, training, routing) vs. **levers outside it** (product fixes, self-service investment, proactive outreach). A support-manager comparison set includes response time as a live candidate; a VP-of-CX or product-org comparison set may not - and the "best" ranking flips.
2. **Levers acting on the ticket** (speed, quality, resolution) vs. **levers acting on the relationship** (SLA calibration, expectation-setting, tone consistency). Ticket-acting levers dominate transactional mixes; relationship-acting levers dominate account-managed / B2B mixes.

The comparison set is not neutral. Whoever draws it constrains what "best" can be.

### A25 - Second-order costs (cost-displacement)

The synthetic point is *not* to render a verdict on whether response-time optimization has net costs. It's that the axis-map has to include a **cost-displacement** dimension: what work does the response-time lever push out of the team's queue, and does the displaced work have its own CSAT signature? Known displacement sinks, drawn from CX literature as leads not citations:

- **Response quality.** Rushed first replies, more templating, less diagnostic depth.
- **First-contact resolution.** Fast first touches close less; issues bounce back.
- **Agent capacity and retention.** Response-time targets enforced without matching staffing predict burnout and attrition, which have their own downstream CSAT tax.
- **Scheduled / non-queue work.** KB writing, root-cause analysis, product feedback loops - all deprioritized under response-time pressure. These are the levers that would otherwise reduce contact volume upstream.

Each displaced item has a delayed, often-invisible CSAT effect. The seed's superlative treats the lever's cost as if it were free or fixed; A25 says the lever's *displacement cost* is where the honest accounting lives.

### A28 - Removing the need to contact support at all

This answer performs the "decide one level up" move explicitly. The seed scopes the question to "levers a customer support team has." Q28 asks whether the more powerful lever - reducing contact volume entirely via product fixes, self-service, proactive outreach - lives *outside* that scope. If it does, the seed's superlative is **scope-conditional**: response time may be the best lever *within a support team's unilateral authority*, while a superior lever exists *for the business* that the support team can't pull alone.

This is not a competing claim in the same category as the seed. It's a scope-refactor: the axis-map needs a **scope-of-authority** axis that names whether the claim is being made from inside the support function or from the business as a whole. Two teams could agree on every empirical fact and disagree on the claim purely because they've drawn scope differently.

### A37 - What the axis-map enables that a verdict would not

A verdict says yes/no. An axis-map is a **routing tool**: it lets a specific team locate itself on each axis, mark where the lever's ranking flips, and read off whether the recommendation applies to them - with legible reasoning a colleague can inspect and dispute. The use-protocol has four moves:

1. Name the team's current position on each axis (value function chosen, comparison set drawn, scope of authority, ticket-species mix, CSAT instrument, baseline vs. expectation, cost-displacement tolerance).
2. Identify axes where the team's position places them in the "lever warranted" region.
3. Identify axes where the team's position places them in the "lever inverted or dominated" region.
4. If regions conflict, name which axis dominates for *this* team's decision context and why.

The map's value is that step 4 produces a *reasoned* recommendation, not an appeal to authority. It also makes the operator's prior - and any competing prior - inspectable: the disagreement lives on a specific axis, not in the claim itself.

## Interactions between answers

- **A7 contextualizes A4.** Naming the value function only becomes tractable *after* the comparison set is named. If the comparison set is "levers within the support team's authority," per-effort mean CSAT makes response time competitive; if the comparison set includes product fixes, per-customer-lifetime CSAT does not. A4 and A7 are not independent axes - A7 has to be answered first, and its answer conditions A4.
- **A28 reframes A7.** A7 says the comparison set determines "best." A28 says the comparison set is itself a scope-of-authority choice. A28 is one level up from A7 - the "decide one level up" move, third sighting in this repo (see process observations).
- **A25 symmetrizes A28.** A28 argues the seed *under-scopes outward* by leaving out product-level levers. A25 argues the seed *under-scopes inward* by leaving out the queue work that response-time optimization silently displaces. Two directions of the same failure mode - outward scope-cropping vs. internal cost-hiding - jointly recasting the claim as a scope-honesty problem rather than a lever-ranking problem. This is the *symmetrizes* [medium] edge from run 005.
- **A37 operationalizes the cluster.** Without A37 the axis-map is analysis; with A37 it's a routing protocol a colleague can apply. This is the *operationalizes* [medium] edge from run 005.

### Cross-cutting stress test - Q35 (operator's disclosed bias)

The operator asked: which axes, honestly answered, would *defeat* the prior that the claim inverts for complex / long-running tickets, rather than confirm it?

- **A4 (value function) is a defeat channel.** If the value function is *per-effort mean CSAT* and the ticket mix is dominated by simple tickets, response-time optimization can win the aggregate call *even while the operator's prior is locally correct on the complex tail*. The prior would be right about complex tickets and wrong about the overall recommendation. The complex-ticket inversion becomes a tail effect the team accepts, not a reason to reject the claim.
- **A7 (comparison set) is a defeat channel.** If the comparison set is drawn narrowly (within-team, ticket-acting), the harm on complex tickets is real but *off-topic* - the lever that would help complex tickets (more time per response, or resolution-time-as-lever) isn't in the set the claim is ranking over. The prior may be pointing at a lever outside the frame.
- **A25 (cost-displacement) supports the prior.** Complex ticket handling is exactly the work that gets displaced when response time is optimized - diagnostic depth, root-cause analysis, careful escalation routing. Answered honestly, this axis strengthens the prior, not weakens it.
- **A28 (scope) reframes the prior.** If the operator's real complaint is that response-time-as-headline crowds out product-fix work that would reduce complex-ticket volume in the first place, the prior isn't about "the claim is false for complex tickets" - it's about "the claim is scoped too narrowly to matter for the org's real leverage." The prior moves one level up.

So of the four answered axes, one strongly supports the prior (A25), two provide honest paths where the prior could be *locally correct but strategically wrong* (A4, A7), and one recasts the prior as a scope critique rather than a truth critique (A28). The prior survives the stress test - but relocates. This is the shape of a well-formed operator bias, not a suppressed one.

## Convergence / verdict

Output shape: **axis-map** (per P3, prose + structured bullets, 7 axes). Each axis names a decision that has to be committed to before the claim is testable, and consequences that flip the lever's ranking. Not all axes are independent; A1-A3 are nested.

### The 7 axes

**Axis 1 - Scope of authority** *(A28)*
- **Choice:** is the claim being made from inside the support function or for the business as a whole?
- **Positions:** *support-team-scoped* (levers the team can unilaterally pull) · *cross-functional* (levers that require product, marketing, or ops partnership) · *business-scoped* (all levers, including "reduce contacts entirely").
- **Consequence:** at support-team scope, response time is a leading candidate. At business scope, product fixes and deflection typically outrank it. Two teams disagreeing on the claim may just be at different scopes.

**Axis 2 - Comparison set** *(A7)*
- **Choice:** which levers is "best" ranked over?
- **Positions:** *ticket-acting only* (response time, quality, FCR, resolution time) · *ticket + relationship-acting* (adds SLA calibration, expectation-setting, tone) · *support + upstream levers* (adds deflection, self-service, product fixes, proactive outreach).
- **Consequence:** determined by Axis 1 but not identical to it. A support-scoped team can still choose whether to include relationship-acting levers. Response time dominates only in the narrowest set.

**Axis 3 - Value function** *(A4)*
- **Choice:** what does "best" optimize?
- **Positions:** *per-effort mean CSAT* · *per-dollar CSAT* · *per-customer-lifetime CSAT* · *worst-case / tail-protection CSAT* · *vector (multi-instrument, aggregation rule required)*.
- **Consequence:** response time wins per-effort mean CSAT most reliably; loses per-customer-lifetime and tail-protection most reliably. Naming this choice is the difference between a testable claim and a rhetorical one.

**Axis 4 - Ticket species mix**
- **Choice:** what fraction of the team's ticket volume is transactional (short-lived, one-touch-resolvable) vs. complex or long-running (multi-touch, requires diagnosis, sometimes cross-team)?
- **Positions:** *high-transactional* (>80% one-touch) · *mixed* · *high-complex* (major share is multi-touch or escalated).
- **Consequence:** response-time optimization's mean-CSAT return holds across positions but its *tail-CSAT* effect inverts as complex share grows. This is the axis the operator's prior lives on. Named explicitly so a team can locate itself and reason about the tail rather than average over it.

**Axis 5 - CSAT instrument**
- **Choice:** what is "satisfaction" measured by?
- **Positions:** *post-resolution CSAT* · *CES (customer effort)* · *retention / churn* · *NPS or relationship-survey* · *vector*.
- **Consequence:** post-resolution CSAT is most sensitive to response time; CES is roughly as sensitive; retention and NPS are much less sensitive and pick up outcome and trust more than speed. A team whose primary CSAT instrument is retention may find response-time optimization dominated on their own dashboard.

**Axis 6 - Baseline and expectation calibration**
- **Choice:** where is the team on the response-time curve *relative to customer expectation* set by SLA, channel norms, and prior interactions?
- **Positions:** *well above expectation floor* (large marginal CSAT gains from faster response) · *at expectation* (marginal gains flatten) · *below expectation but held by SLA promise* (recovery lever, not speed lever) · *below expectation, no calibration* (customer surprise, negative marginal returns from further speed until expectation is repaired).
- **Consequence:** the lever's marginal CSAT is not monotone in speed. Position on this axis determines whether the next unit of speed is worth anything and whether *expectation-calibration* would outrank it as a lever right now.

**Axis 7 - Cost-displacement** *(A25)*
- **Choice:** what work does response-time optimization push out of the queue, and does the displaced work have its own CSAT signature?
- **Positions:** *displacement onto response quality* · *onto FCR* · *onto KB and root-cause work* · *onto agent capacity and retention* · *net-zero (fully funded / tooling-driven)*.
- **Consequence:** the lever's honest cost lives here. A team that funds response-time reduction via tooling and staffing pays a different price than one that funds it via harder work per agent. This axis is where the seed's cost-assumption becomes inspectable.

### How to use the map *(A37)*

For a specific support context: mark position on each axis, then read off:
1. Axes placing you in the "lever warranted" region (support scope, narrow comparison set, per-effort mean CSAT, high-transactional mix, post-resolution CSAT, above expectation floor, net-zero or tolerable displacement) → follow the recommendation.
2. Axes placing you in the "lever inverted or dominated" region (business scope, wide comparison set, tail-protection or lifetime value function, high-complex mix, retention as CSAT instrument, at/below expectation with SLA breach, displacement onto FCR or complex-ticket work) → push back with the axis as the reason.
3. When axes conflict, name which one dominates for *this* decision context and why. That naming is the value of the map.

### Confidence

**Moderate.** The axis-map is coherent, distinguishes seven choices with plausible flip-points, honors the operator's disclosed prior as a stress-testable position rather than a suppressed one, and produces a use-protocol legible to a colleague. What would raise confidence: applying the map to a specific real support context (the operator's, or a documented public case) and checking whether it produces a defensible read that survives colleague inspection. What would lower it: finding that two axes always co-move in practice (collapse to one), or finding a support context the map cannot locate.

## Open questions / off-ramps

- Do Axes 1 (scope), 2 (comparison set), and 3 (value function) always co-move in practice, or can teams occupy independent positions? If they co-move, the map collapses to 5 axes. Test empirically.
- Axis 6 (baseline + expectation) begs a follow-on: is expectation-calibration itself a lever, and where does it rank against response time? Adversarial run candidate.
- Q35's finding - that operator priors relocate rather than defeat under an axis-map - is a candidate observation about *how axis-maps handle disclosed bias*. Worth watching in a future run with a different operator prior.
- **Gateway intents surfaced:**
  - *Adversarial* on Axis 7 (cost-displacement) - build the strongest case that response-time optimization is net-negative on complex-ticket-heavy teams. The operator's prior would fuel this.
  - *Decision-oriented (per context)* - P7-shaped follow-on: the operator applies the map to a real support context they've lived through and decides whether the lever is warranted there.
  - *Stakeholder-map* (M1 chain) - customer / agent / manager / business incentives diverge on this lever. Would populate the axes with cast members.
  - *Empirical sweep* - light. Response-time / CSAT literature exists; treat as leads for Axes 6-7 if pursued.

## Process observations vs. prior runs

- **Third sighting of "decide one level up."** A28 explicitly performed the move (scope one level up from the seed's implicit "within support"), and A28 → A7 → A4 forms a nested-scope chain that resolves the comparative-superlative. First sighting was runs 003/004 (the seed's implicit "we" question); second was run 006 (from `notes/engine-notes.md` candidate watch). This is enough to promote *decide-one-level-up* from [candidate] to [medium] in engine-notes.
- **Comparative-superlative-Claim is a P3 sub-pattern.** The role=Claim / implied-question mismatch flagged in pre-flight did not fight the axis-map; the *Implied-question surfacing* category (new this run) resolved it in divergence. Q6-8 turned the claim back into a question productively, and the axis-map answered the question. Recommend adding a P3.1 sub-pattern to `notes/seed-patterns.md`: "comparative-superlative claim in role=Claim, intent=Synthetic - use implied-question surfacing as the first divergence move."
- **Two new categories both earned their keep.** *Implied-question surfacing* (Q6-8) resolved the role/mismatch. *Provenance* (Q9-10) surfaced the vendor-whitepaper-vs-academic-literature split that constrains Axis 3 (value function) - though Q10 was pruned, Q9 seeded the "vendor tooling optimizes for a specific value function" note. Add both to the engine-notes category list.
- **Prune shape observed: prune-as-question-injection-into-interactions.** The operator flagged Q35 as "really want to see 35 answered - its answer should appear in other questions." That's a fifth pattern beyond the four in engine-notes: the operator neither struck, kept, starred, nor added the question - they *reassigned* it from the answer-pass cluster to the interactions section. The engine picked it up as a cross-cutting stress test. Worth naming.
- **P2 drift did not fire.** The CX literature has strong response-time / CSAT correlations that could have pulled the answer pass toward verdict-rendering. It didn't - the answers stayed at the axis level. The pre-flight watch worked.
- **Fake-axis-map did not fire.** Each of the 7 axes has at least two positions with a named consequence for the claim's ranking. None reduces to "context matters."
- **Operator-bias handling was neither suppressive nor deferential.** Axis 4 (ticket species mix) names the operator's prior explicitly and locates it. The stress test in *Interactions* found one axis strongly supports the prior, two provide paths where the prior is locally right but strategically wrong, and one relocates it as a scope critique. That's the map doing its job - the prior survives with sharper edges, in a different location.
- **Volume and prune ratio.** 38 questions generated, 21 kept (55%), 5 starred (13%). Higher keep-rate than runs 003/004 (~47%) despite normative-adjacent seed. Not enough signal to update the "volume scales with claim type" note, but worth logging.
- **Nothing contradicts prior beliefs.** All engine-notes items that could have fired did so directionally as expected.

## What I'd do next

Apply the axis-map to one concrete support context the operator has lived through - locate the team on each axis, work through the use-protocol, and see whether the map produces a legible read that a colleague could dispute on the axes rather than on the claim. That's the highest-leverage test of the "worth doing vs. wasted" quality gate criterion 2, and it fuels either a decision-oriented follow-on (if the map holds) or a revision (if it doesn't).
