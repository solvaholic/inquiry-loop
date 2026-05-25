# Run 004 - "genai-stakeholder-map"

- **Date:** 2026-05-24
- **Operator:** @solvaholic
- **Engine:** Copilot CLI (Claude Opus 4.7)

## Seed
- **Statement:** How might we ensure that solutions produced by generative AI benefit the most people at the lowest environmental cost? (Carried forward from run 003; engine assumed this from "Why this seed" - flag if a different statement was intended.)
- **Initial role:** Question
- **Intent:** Stakeholder-map (new) - identify stakeholder groups, their hopes and fears, and the power types they hold; flag where thedesign team's available power (referent / informative / connection) intersects with each group.
- **Why this seed:** Continuing run 003. Run 003 produced an axis map but did not deliver stakeholders or hopes/fears. This run tests whether explicit stakeholder-mappingintent produces that output, and whether run 003's axes (especially A1's solution-readings) get usefully consumed.

### Intent candidates (pick one or name a new one)
- *Interpretive* - understand what the speaker means to convey
- *Conditional / empirical* - learn under what conditions the claim is true
- *Adversarial* - build a reasoned argument against the claim
- *Decision-oriented* - decide whether to act on the claim
- *Evaluative* - evaluate the claim as a piece of research
- *Applicative* - learn what else co-varies that's actionable for the operator
- *Stakeholder-map:* identify stakeholder groups, their hopes and fears, and the power types they hold; flag where thedesign team's available power (referent / informative / connection) intersects with each group

## Pre-flight notes (from engine)

Four things about this seed shape what Round 1 should look like, and they all reference run 003 explicitly. **Findings from run 003 I'm using in pre-flight are called out inline in bold.**

1. **Same seed, new intent.** Role is still Question (as in 003), but Intent shifts from *Synthetic* (axis-mapping) to *Stakeholder-map* (cast-list + hopes/fears + power-type). Per engine-notes' "Cluster by intent, not by category [high]" and "Output shape depends on intent [medium]," the answer pass should produce a stakeholder map (groups × hopes × fears × power), not another axis map. Watch for the loop wanting to re-litigate axes from 003 instead.

2. **Stakeholder-map is a new intent type.** Not in engine-notes' list of six. Operator-coined, like *Synthetic* was in 003. If this run produces useful output, the intent list grows again - which keeps the candidate from engine-notes alive that the intent list "isn't fixed and probably grows."

3. **Run 003's outputs are inputs here.** Specifically:
   - **A1's three readings of "solution"** (output / workflow / capability-shift) - the cast list almost certainly differs per reading. Output-as-solution puts task-prompters central; workflow puts incumbents-of-the-workflow central; capability-shift puts the not-yet-served central. **Operator's lean toward capability-shift** (run 003 A1, A17) is the working assumption, but I'll hold the other two open as parameters rather than committing for the team.
   - **A1's "net-good by definition" constraint** (from operator's prune-time question on Q22/Q26) - excludes some would-be stakeholders (e.g., bad-actor prompters) from the legitimate cast.
   - **A5's cost decomposition** (energy / water / mineral, accounted at draw-location) - directly names stakeholder *locations*: data-center neighbors, water-stressed regions, extraction sites, e-waste regions. These are stakeholders this run cannot skip.
   - **A17's coverage-ratio framing** ("benefit most people" = coverage over the *need-and-want* population) - defines the beneficiary stakeholder set as need-and-want, not headcount.
   - **A18's three regimes** (additive / substitutive / inducement) - substitutive deployments create a *displaced* stakeholder group; inducement deployments create a downstream-impact group whose hopes/fears differ from direct users.
   - **A25's cost-bearer-as-decider** + the proposed ***symmetrizes*** edge - the map should be honest about which stakeholders currently have voice vs. which the team would need to give voice to. The benefit-side/cost-side symmetry from 003 carries over.
   - **003 Q9 (displaced), Q11 (absent perspectives), Q12 (non-human stakeholders)** were operator-pruned in 003 but operator notes on (11) and (12) said "the team will need to ask this question." This run is where they re-enter.
   - **Dependency-aware prune** (003 process observation) - I should expect operator notes like "(X) scales with (1)." Stakeholder questions will plausibly scale with A1's reading and with A18's regime.

4. **Power-type vocabulary is supplied by the intent.** Operator names *referent / informative / connection* as the team's available power. That's a partial slice of French-Raven's bases of power (which also includes legitimate, reward, coercive, expert). Pre-flight question worth flagging: is the named list a *constraint* (these are all we have) or a *preference* (these are the ones we want to lean on)? The map differs sharply between those readings. I'll generate at least one Round 1 question that surfaces this.

**Constraints / posture:**
- **No web-search Round 1**, same as 003. Stakeholder maps from compute are notional anyway; the value is in seeing *which* groups the team hadn't named, not in citation-grade demographics.
- **Volume:** aiming for ~20-26 questions. Run 003 generated 32 (operator kept ~47%); run 002 generated 22 (kept ~73%). Normative-stakeholder material may be diffuse like 003 was; I'll trim as I go but expect the operator's prune ratio to land closer to 003 than 002.
- **Categories:** keeping 003's added *Stakeholder probes*. Adding two new ones this run: *Hopes & fears probes* and *Power probes*. Without those, the intent's three nouns (stakeholders / hopes-fears / power) don't all have a home. Logged at bottom of divergence section.
- **Self-application watch.** Run 003's Q30 ("is this inquiry itself a defensible use of GenAI by its own criteria?") was a starred-but-unanswered gateway. The self-application form for *this* run is "who are inquiry-loop's stakeholders?" - included as Q23.

## Diverge - Round 1 questions

Tag questions by category. The categories below are *suggestions from prior runs*, not a fixed list. Skip ones that don't fit, invent new ones if needed. Note any new categories at the bottom of this section.

Operator: cross out junk (`~~strikethrough~~` or ❌), star (★) what's worth pursuing, add anything missing.

### Probe the terms (what must be true for this to even parse?)
1. * "Stakeholder group" - sliced how? By role (user / funder / affected-party), by demographic, by relationship-to-deployment, or by power-position? Different slicings yield non-overlapping maps.
2. * "Hopes" vs "fears" - same object differently signed (gain vs avoidance), or different objects (aspiration vs threat)? Treating them as mirror images may hide stakeholders whose fears are about things they never hoped for.
~~3. "Power types" - the intent names *referent / informative / connection* as the team's available power. French-Raven's full set also includes *legitimate*, *reward*, *coercive*, *expert*. Is the named list a constraint ("these are all we have") or a preference ("these are the ones we'd use")? The map differs.~~
~~4. "Referent power" - influence via identification / respect. Whose respect is the team trading on, and whom does the team identify with such that they'd want others to identify alongside? Easy to claim, hard to audit.~~
~~5. "Informative power" - influence via what one knows that others don't, or via shaping what counts as information. Distinct from *expert* power (positional credentialing). Which does the team actually have?~~
~~6. "Connection power" - influence via who'll take your call. Whose calls does the team take? Whose calls does the team make? Asymmetry there is the lever.~~
~~7. "The design team" - same unresolved "we" question from run 003 (Q6). Internal vendor team? Cross-org coalition? Independent research group? The team's *own* power profile depends entirely on this.~~

### Stakeholder probes (carried over from run 003)
* 8. Who is in the cast list, *parameterized by A1's solution reading*? Capability-shift puts not-yet-served populations central; workflow puts current-workflow incumbents central; output-as-solution puts task-prompters central. Three different maps; pick or hold open.
* 9. Who appeared in 003's divergence but never made a stakeholder list? Specifically: data-center neighbors and water-stressed-region residents (A5), extraction-site and e-waste-region communities (A5), displaced workers (003 Q9, deferred), cost-side deciders (A25).
~~10. Who is *absent* from the design conversation and could legitimately speak for them? (Reviving 003 Q11, which operator pruned but noted the team would need to ask.)~~
* 11. Are non-human stakeholders (ecosystems near data centers, downstream watersheds, future generations) in scope, and who speaks for them? (Reviving 003 Q12, same status.)
* 12. Three distinct roles worth separating in the cast: *beneficiaries* (per A17's need-and-want), *cost-bearers* (per A5's draw-location), *deciders* (per A25). Some stakeholders occupy more than one; the interesting groups are the ones who occupy only one.
~~13. Under A18's *inducement* regime, a new stakeholder appears: people who weren't doing the task before and now are. Are they beneficiaries, or instrumentalized labor / attention? The hope/fear map differs by which.~~

### Hopes & fears probes (NEW - see "New categories invented this run")
* 14. For each stakeholder group, what is the *modal hope* - the upside they'd most want this work to deliver? (Cast in their words, not the team's.)
* 15. What is the *modal fear* - the downside they'd most want to avoid? Fears are often more specific and more diagnostic than hopes.
~~16. Where do one group's hopes structurally resemble another group's fears? (E.g., beneficiary access-expansion hopes can be incumbent-workflow displacement fears. The *symmetrizes* edge from 003 likely reappears here.)~~
~~17. Whose hopes/fears are *legible* to the team (they hear them through normal channels) vs *illegible* (they have to deliberately go look)? Legibility is itself a power asymmetry.~~
* 18. Which hopes/fears are *stable* across A1's three readings, and which flip sign? Stable ones are robust map content; flippers are decision-forcers for the team.

### Power probes (NEW - see "New categories invented this run")
* 19. For each stakeholder, what power do *they* hold over the team? (Coercive: regulators, large funders. Expert: technical reviewers, domain authorities. Connection: institutional sponsors. Referent: aligned communities whose endorsement matters.)
~~20. Where does the team's *referent / informative / connection* power intersect each group? Some groups: the team has zero leverage - the relationship must run the other way (the team needs *their* power borrowed in).~~
~~21. Where's the structural asymmetry? Groups where team-power is high and their-power is low → ethical-care zone. Groups where team-power is low and their-power is high → strategy/alliance zone. The interesting groups are the ones where both are low (neglected) or both are high (negotiated).~~
~~22. Does the team's "available power" change with partners? A credentialed researcher adds expert power the team didn't have; a community organizer adds referent power within their community. Maps should be honest about *borrowable* power as well as native power.~~

### Test-the-assumption / self-checks
~~23. Assumes stakeholders are *groups* with shared hopes/fears. They're usually heterogeneous within. When does grouping clarify, and when does it erase? (E.g., "users in low-resource-language regions" hides as much as it reveals.)~~
* 24. Assumes French-Raven is the right power vocabulary. Other vocabularies exist (Lukes' three faces of power; structural / relational power; capabilities approach). Is the choice load-bearing or just convenient?
* 25. Self-application: who are *inquiry-loop's* stakeholders, what are their hopes/fears, and what power does the engine (and its operator) hold? (Mirrors 003's Q30 gateway intent.)

### Conditions / boundaries
* 26. Does the map differ per A1's solution reading? Almost certainly yes (see Q8). Commit now: does this run produce one map per reading, or one map that holds the choice open as a parameter? Engine recommends the latter for Round 1.
~~27. Does the map have a useful timestamp? Hopes/fears shift as deployment unfolds. A pre-deployment map differs from a six-months-in map. Which does this run produce?~~

### Generative
~~28. What does the team *do* with the map? If the answer is "post it on a wall," the map's wrong. The map should make at least one or two decisions easier - which?~~

### New categories invented this run
- *Hopes & fears probes*: per-stakeholder elicitation of modal hopes, modal fears, structural mirroring between groups, legibility asymmetry, and stability across A1's readings. Distinct from *Stakeholder probes* (which interrogates *who is in the cast*) and from *Probe the terms* (which interrogates *words*). Hopes & fears probes interrogate *what each named stakeholder wants and dreads*. Strong fit for stakeholder-map intent; likely useful for decision-oriented and synthetic intents too.
- *Power probes*: per-stakeholder mapping of (a) power they hold over the team, (b) where the team's available power touches them, (c) asymmetries and zones (ethical-care / strategy / neglected / negotiated), (d) borrowable power via partnerships. Distinct from *Hopes & fears* (what they want) - this is *what they can do, and what we can do to/with them*. Strong fit for stakeholder-map; useful for adversarial and decision-oriented intents too.

## Operator notes / prune
- Thanks for pulling in the Statement from 003! I forgot to enter it. You're correct to choose that same Statement again.
- "excludes some would-be stakeholders (e.g., bad-actor prompters) from the legitimate cast" .. be careful with that. If there are bad actors in our supply chain (whatever "bad" means), we should not ignore them.
- (3) For this run the operator's team only has referent, informative, and connection power. It DOES have access to potential collaborators with expert power. It MAY have access to collaborators with other types of power.
- (4), (5), (6) These matter, but cannot be answered until the team considers outputs of this run.
- (7) Assume less formality in the operator's process. It's less like funding a project team to do a thing, more like smacking atoms together to see what happens.
- (8) If successful, this run should fill all 3 maps in a way that lets the design team notice common cast members and relationship patterns.
- (12) I'd say they're all interesting right now, and stakeholders who occupy only one role may interesting for different reasons than stakeholders who occupy more than one role.
- (14), (15) Since we're not clear on what this work will deliver, do not constrain hopes and fears to it. Rather, put any hopes and fears in scope if they relate to subjects and parties identified. We don't care if Software Engineers in Republic of Foo all share an irrational fear of seeing a Lowercase Final Sigma; We do care if they fear their employers may be subsumed by vibe coding schlock peddlers.
- (20), (21), (22) Yes, definitely answer - just not on this pass. These depend on (4), (5), (6).
- (25) I like the self-reflection aspects of this. Study a concrete example.
- (27) Think "right now" or "last updated". Before making any predictions, we'll want to notice what's actively changing and reason about it with Wardley Maps.
- (28) Maybe "Given Foo, Bar, and Baz, how is value delivered to end users and what cost/impact does that have?"

## Answer pass - Round 1

**Cluster:** Q8, Q12, Q14, Q15, Q19 (with Q1, Q2, Q9, Q11 used in service; Q18 handled in *Interactions*; Q25 answered separately as a concrete self-application; Q24 noted as a methodology hedge; Q26 resolved by operator's prune of Q8 → produce all three maps).

**Why this cluster:** It is the literal deliverable named by the intent - cast lists (Q8), role-structure across the cast (Q12), modal hopes (Q14), modal fears (Q15), and power-they-hold-over-the-team (Q19). The deferred power-questions (Q20-22) wait for the team to define its own power, per your prune.

**Correction from pre-flight before the cluster runs.** I wrote that 003's "net-good by definition" constraint excludes "bad-actor prompters" from the legitimate cast. Your prune corrects this: that constraint applied to whether an *output* counts as "a solution," not to who counts as a *stakeholder*. Bad actors in the supply chain - non-consenting scraped creators, exploited annotators, prompters whose use cases are harmful - **belong in the map**, sometimes as harm-causers we need to design against, sometimes as harmed parties whose voice is structurally suppressed. I've included them throughout.

Working scope for hopes/fears (per your Q14/Q15 note): any hope or fear of a named stakeholder that *relates to the subjects and parties this map identifies* is in scope. The Sigma test - if it has no plausible connection to deployment, supply chain, displacement, environment, or trust, leave it out.

### A8 / A9 / A11 - Three cast lists, one per A1 reading

For each reading I list the cast in three bands - *central* (the reading puts them at the heart of the map), *structural* (always present regardless of reading), and *background-but-named* (often invisible; the run insists on naming them).

**Reading 1: Output-as-solution** (unit = per-output)

- *Central:* task-prompters (developers, knowledge workers, students, hobbyists); output-recipients (readers of AI-drafted text, viewers of AI images, people on the other side of an AI-touched email)
- *Structural:* annotators / RLHF workers; model providers and platform aggregators; the operator's team and its borrowable-expert collaborators; cost-bearer geographies (data-center neighbors, water-stressed regions, extraction-site communities, e-waste-handling regions); non-consenting content creators whose work trained the model; bad-actor prompters (phishing, fraud, disinfo) - present in this reading specifically because output-as-solution makes individual outputs the moral unit, which is exactly where bad-actor outputs live
- *Background-but-named:* non-human stakeholders accessed via proxy (ecosystems near data centers, downstream watersheds, future generations); workflow-incumbents barely visible at this reading and easy to miss

**Reading 2: Workflow-as-solution** (unit = end-to-end workflow GenAI participates in)

- *Central:* workflow incumbents (translators, paralegals, junior radiologists, customer-support workers, software engineers, copy-editors); workflow beneficiaries (patients, clients, students, end-customers); workflow gatekeepers (managers, professional bodies, regulators); quality auditors who can judge whether the workflow output is good (often the same people as the displaced incumbents - a tension)
- *Structural:* same as reading 1
- *Background-but-named:* not-yet-served populations (less visible here than under reading 3, because workflows by definition already exist); bad actors who exploit workflow shortcuts at scale (deepfake services, automated fraud rings)

**Reading 3: Capability-shift-as-solution** (unit = newly-possible-for-someone)

- *Central:* not-yet-served populations (people who currently can't access X - non-coders, speakers of low-resource languages, communities without affordable legal / medical / financial advisory); trust-mediators (local organizations, community health workers, librarians, NGOs) whom the not-yet-served would actually ask before trusting an AI tool; existing experts in shifted roles (radiologists doing oversight rather than primary read, translators doing editing rather than drafting)
- *Structural:* same as readings 1 and 2
- *Background-but-named:* capability-blockers (licensure bodies, professional gatekeepers) who may legitimately say "you still need a credentialed human" and whose veto is sometimes a feature, not a bug; predators dressed as enablers (scams targeting newly-empowered users)

### A12 - Role structure across the three maps (beneficiary / cost-bearer / decider)

Per your prune: both sole-role and multi-role cast members are interesting, for different reasons.

**Sole-role (interesting *because* they only occupy one):**
- *Beneficiary-only:* not-yet-served populations under reading 3. They are who the work is allegedly for, and they have neither cost exposure nor decision power. **This is the alignment-test position** - if their hopes/fears don't shape the design, the seed's "benefit the most people" is rhetorical.
- *Cost-bearer-only:* extraction-site communities, e-waste-handling regions, downstream watersheds. They bear costs without benefit and without voice. **This is the justice-test position** - per A25, their consent is structurally missing.
- *Decider-only:* model providers, platform aggregators, large enterprise buyers. They neither bear the direct environmental cost nor receive the direct benefit (their benefit is intermediated through revenue). **This is the accountability-test position** - they decide, others bear the consequences.

**Multi-role (interesting *because* they overlap):**
- *Beneficiary + decider:* task-prompters (reading 1), enterprise buyers (reading 2). They benefit and choose. They're the easy stakeholders to design for; risk is that they crowd out the other roles in the team's attention.
- *Beneficiary + cost-bearer:* data-center-adjacent communities who also use the tools (some, not all - and demographically uneven). They make the seed's "lowest environmental cost" personal in a way the team should not overlook.
- *Beneficiary + cost-bearer + decider:* trust-mediators under reading 3. They benefit if the tool works (their constituency is helped), they bear reputational and trust cost if it fails, and they decide whether to recommend it. This is the **lever stakeholder** - the rare group whose interests are aligned across all three axes, which is why community-trust-mediated rollouts work when direct rollouts fail.

### A14 / A15 - Modal hopes and fears, per stakeholder

Scoped to subjects/parties in the map, Sigma-test applied.

| Stakeholder | Modal hope | Modal fear |
|---|---|---|
| Task-prompters | Augmentation that elevates their judgment without erasing it | Becoming dependent; losing the skill they're augmenting; being judged either for using GenAI or for refusing to |
| Workflow incumbents | Being given the tool *and* the authority to use it well | Being displaced before retirement; being de-skilled while still in role; being held to faster timelines without commensurate resources |
| Not-yet-served populations | Actual access to capability they've been excluded from | A degraded substitute (a chatbot where a doctor was needed) sold as if it were the real thing |
| Trust-mediators | Being able to extend trust to AI tools without compromising the trust they've spent years building | Their constituency being harmed by a tool the mediator endorsed |
| Existing experts (shifted roles) | Their expertise becomes more valuable, not less, by being applied to harder cases | Their role narrows to rubber-stamping AI output; liability without authority |
| Annotators / RLHF workers | Stable, well-paid, humane work; collective voice in conditions | Race-to-bottom wages; traumatic content exposure; deskilling; invisibility |
| Cost-bearer geographies (data-center, water, extraction, e-waste) | Either none of this happens near them, or if it does, the economic benefit lands locally and consent was sought | Environmental degradation without local benefit; cumulative cascading damage; being treated as an externality |
| Non-consenting scraped creators | Consent, compensation, attribution; the ability to opt out meaningfully | Permanent dispossession of their voice / style / archive |
| Model providers / platform aggregators | Sustained moat; market dominance; favorable regulation | Regulation that constrains them more than competitors; commoditization; model collapse; reputational events |
| Gatekeepers (regulators, professional bodies) | Orderly integration that protects their constituency and their own legitimacy | Being made irrelevant; being blamed for harms they didn't cause; regulatory capture either direction |
| Bad-actor users (phishing, fraud, disinfo, deepfakes) | Cheap, deniable, scalable capability for harm | Friction; attribution; detection; counter-tooling |
| Non-human (via proxy) | Avoid cumulative impact; preserve options for adaptation | Silent cascading damage that no proxy sees in time |
| The operator's team itself | Producing a map that changes at least one decision; building the muscle to do this kind of work without it becoming bureaucracy | The map sits on a wall; the work feels rigorous but isn't; over-claiming what they learned |

Bad-actor stakeholders are included on principle, not symmetry. Their hopes are not normatively equivalent; mapping them is for harm-reduction design (where to put friction, what tactics to detect), not for serving them.

### A19 - Power each stakeholder holds *over the team*

Using French-Raven for the column headers, *not* because it's the only vocabulary (see Q24), but because your intent already used three of its categories. Q24's hedge stays open.

| Stakeholder | Coercive | Reward | Legitimate | Expert | Referent | Informative | Notes |
|---|---|---|---|---|---|---|---|
| Task-prompters | low | low | medium (they're the named user) | low | low individually, medium collectively | high (they tell the team what works) | Easy to over-weight because they're loud and present |
| Workflow incumbents | low | low | low | **high** (they know if the AI is actually doing the work right) | medium (peer endorsement) | high (they catch failures the team won't) | Often confused with task-prompters; usually different people |
| Not-yet-served | low | low | low | low | **high** (their endorsement is the legitimacy the work is for) | medium (they reveal what's actually needed if asked) | Their power is mostly latent; the team must seek it out |
| Trust-mediators | low | low | medium (within their constituency) | medium | **high** | high | The borrowable-expert path runs through here too |
| Existing experts (shifted) | low | low | medium (credentialed) | **high** | medium | high | Borrowable expert power - the team's main route to expert credibility |
| Annotators | low | low | low | medium (about their own work) | low individually, rising collectively | medium (leaks, journalism) | Power growing via union efforts and investigative reporting |
| Cost-bearer geographies | low directly; **high via local regulators** | low | low directly; medium via local govt | medium (about their own conditions) | medium | high (via journalism) | Power runs through proxies; the team's job is not to be the entity that ignores those proxies |
| Non-consenting scraped creators | **high and rising** (lawsuits) | low | medium (rights claims) | high (about their own work) | medium (within their communities) | high | A live legal frontier; ignore at the team's peril |
| Model providers | **high** (TOS, API access, rate limits) | **high** (free credits, partnership tiers) | medium | **high** (about the model) | medium | medium | The team's most asymmetric relationship |
| Gatekeepers | **high** (regulatory) | low | **high** | medium | medium | medium | Predictable but slow |
| Bad-actor users | medium (they create liability for the team) | low | none | low | low | high (their tactics reveal vulnerabilities) | Power is structural - they make the team responsible for misuse |
| Non-human (via proxy) | none directly | none | none via proxy: medium | low | medium via proxy | medium via proxy | All power is mediated; team should know which proxies it actually listens to |
| Operator's team itself | low (it has no authority over deployment) | low | low | medium (in its own niche) | medium (within its own community) | medium-to-high (it shapes what its outputs say) | "Smacking atoms together" is itself informative power - publishing the map *is* the power move |

The team's *available* power (referent / informative / connection) intersects most cleanly with: not-yet-served (referent: who the team is identified-with shapes whose endorsement carries), trust-mediators (connection: whose calls the team can get), existing-experts and workflow-incumbents (informative + connection: the team can both surface what they say and put them in front of decision-makers). The team has near-zero leverage on model providers and gatekeepers and shouldn't pretend otherwise; the only path there is borrowed-expert / borrowed-coercive power via collaborators.

### A25 - Self-application: inquiry-loop's stakeholders, concrete example (this run)

Treating this very run as the concrete example, per your prune.

| Stakeholder | Role(s) | Modal hope | Modal fear | Power over the engine/operator |
|---|---|---|---|---|
| Operator (@solvaholic) | Beneficiary + decider + (tiny) cost-bearer | Real critical-thinking augmentation; building the muscle | Confident-sounding outputs they ship without questioning | Sets the prompt, prunes, owns the repo - **maximal direct power** |
| Future operators (if this becomes a tool) | Not-yet-served beneficiaries | The conventions the engine learns are good enough to inherit | Inheriting a method that flatters the asker | Latent referent power - the project's legitimacy depends on them |
| Design teams using inquiry-loop outputs | Secondary beneficiaries; sometimes deciders for whom the loop's outputs land | A map that changes at least one decision | A map that they treat as more authoritative than it is | Informative - their feedback shapes the engine's posture |
| Model provider (Anthropic via GitHub Copilot CLI) | Decider over what model runs; cost-bearer at draw location for compute | Productive use of capability that drives adoption | Loop produces outputs that cause user harm | High coercive (model availability, TOS); high expert |
| Compute provider (data centers running the model) | Cost-bearer at draw location | Predictable demand, paid kWh | Local environmental backlash | Mediated via model provider |
| Scraped-content creators (work trained the model) | Cost-bearer + non-consenting supply chain | Acknowledgement that their work is part of the substrate | Permanent silent appropriation | Growing legal/coercive via lawsuits; **zero direct power here** |
| Inquiry-loop's own subjects (people the run discusses, e.g., everyone in this map) | Subjects of representation | Being represented in a way they'd recognize | Being represented in a way that flattens them | Zero direct; referent if the operator listens to feedback |

The team's "smack atoms together" posture is doing real work here. Inquiry-loop as a methodology has **referent power within a small community of operators**, **informative power via this repo's public artifacts**, and **connection power only insofar as the operator's network carries it**. It has none of the other four French-Raven bases. That's an honest map of the engine itself.

The fear that matters most for the engine: producing a sophisticated-looking artifact that an operator ships without challenge. The map above is exactly the kind of artifact that risks this - so the verdict needs to be honest about confidence.

## Interactions between answers

- **A8 *makes-central* A12.** The three maps' value isn't the cast list itself, it's that the *role-structure* (sole-role vs multi-role) is largely stable across them. The cost-bearer-only and decider-only positions barely shift between readings; the beneficiary-only position shifts the most. That stability is the finding.
- **A12 *contextualizes* A19.** The team's near-zero leverage on decider-only stakeholders (model providers) is structural, not incidental. It can't be fixed by trying harder; only by borrowing power from collaborators (expert / coercive) or by giving up on direct influence and shifting to indirect (informative power via published maps).
- **A14 + A15 *symmetrize* A19.** The 003-proposed *symmetrizes* edge appears again, this time across three columns: every stakeholder's modal fear maps onto another stakeholder's modal hope. *Workflow-incumbent fear of displacement* mirrors *task-prompter hope of cheap output*. *Not-yet-served hope of real access* mirrors *capability-blocker fear of unsafe substitution*. *Cost-bearer-geography hope of local-benefit-or-don't-build* mirrors *model-provider hope of frictionless capacity*. The map has a structural anti-symmetry the team can use as a friction-finding tool. **This is one more run for *symmetrizes*; promote toward [medium] in engine-notes.**
- **A18's stable-vs-flipping synthesis** (the operator's question, answered here in interactions per cluster economy):
  - *Stable across all three A1 readings:* cost-bearer-geography hopes/fears; annotator labor conditions; non-consenting-creator dispossession; model-provider profit motives; non-human stakeholder vulnerability; bad-actor opportunism. These are the **load-bearing map content** - they're true regardless of which reading the team picks.
  - *Flips with reading:* workflow-incumbents (invisible under output, central and threatened under workflow, adjacent-experts under capability-shift); not-yet-served (invisible under output, secondary under workflow, central under capability-shift); task-prompters (central under output, peripheral under capability-shift). These are the **decision-forcing positions** - committing to a reading commits to which of these groups the team is centered on.
  - **Design implication:** the team can act on the stable rows *now*, regardless of how A1 lands. They cannot act on the flipping rows until they pick a reading.
- **A25 ↔ the rest: a new edge candidate.** Self-application isn't *reframing*, *deflating*, or *symmetrizing* the other answers. It's running them as a method on the engine itself - testing whether the map's categories survive applied to their own producer. I want to call this ***self-test*** (or ***eats-its-own-cooking***): an edge where applying an answer's method to the thing that produced it either validates the categories or breaks them. Worth proposing for engine-notes; it generalizes beyond this run (e.g., any inquiry-loop methodology claim ought to survive being run on itself).
- **Bad-actor inclusion (your correction) *deflates* a claim from my pre-flight.** Pre-flight implied the 003 "net-good by definition" constraint thinned the cast list. It doesn't. The constraint applies to outputs-as-solutions; cast lists must be honest about the full supply chain including its harmful actors. The honest stakeholder map is *wider* than the legitimate-solution map, and that gap is itself a finding for the team.

## Convergence / verdict

Intent was Stakeholder-map, a new shape. The right output is a **three-map stakeholder atlas with stable-vs-flipping decomposition, role-structure overlay, hopes/fears table, and team-power-asymmetry table**. That atlas is above. Its key findings, in priority order for a design team:

1. **The "smacking atoms together" team can act on the stable rows now.** Cost-bearer-geography concerns, annotator conditions, non-consenting-creator dispossession, non-human proxy-voice gaps, and bad-actor-supply-chain mapping do not depend on A1. Picking A1 is not a precondition to engaging these.
2. **Picking A1 is a precondition for the flipping rows.** Workflow-incumbents, not-yet-served, and task-prompters change role-weight sharply across readings. Treating them simultaneously is incoherent.
3. **The team's available power (referent / informative / connection) lands cleanly on five groups:** not-yet-served, trust-mediators, workflow-incumbents, existing-experts (shifted), and cost-bearer geographies (via journalism / proxies). It lands weakly to not at all on five groups: model providers, gatekeepers, scraped creators, bad-actor users, non-human stakeholders. **For those second five, the only path is borrowed power - which means the collaborators the team chooses matter as much as the work itself.**
4. **The *lever stakeholder* (trust-mediators) is where all three roles overlap and where the team's available power has highest leverage.** If the team can name only one stakeholder group to engage deeply this quarter, that's the one.
5. **The operator's correction matters: bad actors stay in the map.** The stakeholder map is *wider* than the legitimate-solution map. That gap (who is on the map but not in the legitimate cast) is a harm-reduction design surface.

**Confidence:** moderate.

- What would lower it: a design team finding a stakeholder category not in the map (most likely a sectoral one - e.g., insurers as deciders, or sovereign-AI-funders as new gatekeepers); the hopes/fears table failing the Sigma test for a specific group when the team interviews them.
- What would raise it: a second stakeholder-map run on a different normative seed where the *stable-vs-flipping* pattern reappears (which would suggest the decomposition generalizes beyond this seed); the *symmetrizes* edge surviving its third appearance.

## Open questions / off-ramps

- **Q20-Q22 (the deferred power-intersection questions)** are the natural Round 2, once the team has decided whether referent/informative/connection are constraint or preference (Q3, per your prune note: for this team, they're the constraint, with expert and possibly others available via collaborators).
- **Q24 (alternative power vocabulary)** stays open. French-Raven worked for this map; Lukes' three faces of power, or the capabilities approach, would probably surface different patterns - particularly for the not-yet-served (capabilities approach is built for them) and for bad actors (Lukes' third face - shaping what's even thinkable - is built for cases where harm hides in absence).
- **Q26 (per-reading map vs parameterized map)** resolved by operator: produce all three. That decision is now load-bearing for the run and should be added to engine-notes as a methodology pattern - *"when stakeholders shift with a prior axis choice, produce the per-axis maps and then extract the stable-vs-flipping decomposition; don't try to parameterize."*
- **Q27 ("right now / last updated")** deferred per your prune; the next pass should add a Wardley-map overlay to reason about what's actively changing in the map. Likely to land in Round 2 or Run 005.
- **Q28 reframed by operator: "Given Foo, Bar, and Baz, how is value delivered to end users and what cost/impact does that have?"** This is a different intent - *value-flow / impact-trace* - not stakeholder-map. Adding to the gateway-intent list for engine-notes.
- **Gateway intents this run made visible:**
  - *Value-flow / impact-trace* (per your Q28 reframe)
  - *Wardley-map* (per your Q27 note - what's actively changing in the map)
  - *Self-test* applied to inquiry-loop's own methodology (per A25)

## Process observations vs. prior runs

- **Stakeholder-map as a new intent produced a tabular output shape.** Runs 001/002/003 produced meaning-maps / verdicts / axis-maps - all primarily prose. This run wanted tables, hard, because the cast × hopes × fears × power structure is genuinely matrix-shaped. **Engine-notes update:** intent shapes not just *what* output the answer pass produces, but its *medium* (prose vs table vs other). Worth a [candidate] entry.
- **Operator prune deferred a sub-block of questions (Q20-Q22) because they depend on outputs of *this* run.** That's structurally different from 003's dependency-aware prune (which described questions depending on *other questions in the same round*). 004's pattern is **inter-round dependency** - "answer these in round 2 once we have these in round 1." Worth distinguishing from intra-round dependency in engine-notes.
- **Operator correction (bad-actor inclusion) caught a real engine error.** Pre-flight mis-applied a 003 constraint that wasn't transferable. **Engine-notes candidate:** *"Constraints from prior runs are domain-specific; verify scope before re-applying."* Adjacent to but distinct from the existing belief that intent belongs in the seed.
- ***symmetrizes* survived its second appearance.** 003 proposed it as a candidate; 004 reused it on a fundamentally different cast (hopes-mirror-fears rather than benefit-side-mirrors-cost-side). Strong case to upgrade from [candidate] to [medium] in engine-notes.
- **New edge candidate proposed: *self-test* (a.k.a. *eats-its-own-cooking*).** An answer is *self-tested* when its method is applied to the producer of the answer. A25 is the clearest example so far. Add to candidate vocabulary.
- **No web-search Round 1 worked (again).** Two runs in a row (003, 004) on normative material have generated useful output without retrieval. The "leads, not citations" rule remains right; the *prior* belief that empirical seeds need retrieval (run 002) and definitional/normative seeds do not is now [medium]-supported.
- **Question volume:** 28 generated, ~13 starred (~46%). Almost identical to 003's ~47%. The "normative seeds prune harder" hypothesis from 003 is now [medium]-supported. Run 002's ~73% kept ratio looks like it was the outlier, not 003.
- **No contradictions flagged with prior beliefs.** The one self-correction was my own pre-flight error, caught by your prune - which is the loop working as intended, not a contradiction.

## What I'd do next

1. **Update `notes/engine-notes.md`** with: (a) *Stakeholder-map* as a new observed intent, (b) intent-shapes-output-medium as [candidate], (c) inter-round vs intra-round prune-dependency distinction, (d) bad-actor-inclusion / constraint-scope-doesn't-transfer caveat, (e) *symmetrizes* promoted to [medium], (f) *self-test* added to candidate edge vocabulary, (g) gateway intents *value-flow*, *Wardley-map*, *self-test-on-methodology*. Highest leverage for the next run.
2. **Round 2 on Q20-Q22**, only after the team has had a chance to sit with this map and decide what to call its own power (and what borrowed power it can realistically draw on). Without that, Round 2 would be guessing.

Engine recommends (1) regardless. (2) is operator-paced.
