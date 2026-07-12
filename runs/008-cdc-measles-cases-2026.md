# Run 008 - "cdc-measles-cases-2026"

- **Date:** 2026-07-11
- **Operator:** @solvaholic
- **Engine:** Claude Opus 4.8 (via GitHub Copilot CLI)

## Seed
- **Statement:** CDC reported 2,231 confirmed measles cases in 2026 with 93% outbreak-associated.
- **Initial role:** Evidence
- **Engine-task intent:** Evaluative - evaluate the evidence as a piece of research
- **Downstream purpose:** Applicative - carry findings into a downstream context (inform a conversation, shape a recommendation)
- **Operator stance toward the seed:** familiar
- **Why this seed:** Interesting and relevant topic, and the operator wants to exercise the Evidence role (untested in runs 001-006) and Evaluative intent (never explicitly selected in prior runs).

> **Note on the intent split:** this run uses the engine-task intent / downstream purpose split from `runs/_template.md`. Engine-task is Evaluative (evaluate the quality and reach of this evidence); downstream purpose is Applicative (carry findings into a real-world context).

### Engine-task intent candidates (pick one or name a new one)
What kind of work should the engine do during the run?
- *Interpretive* - understand what the speaker means to convey
- *Conditional / empirical* - learn under what conditions the claim is true
- **Evaluative** - evaluate the claim as a piece of research **(selected)**
- *Synthetic* - map and synthesize relevant observations, assumptions, and questions (coined in run 003)
- *Stakeholder-map* - identify stakeholder groups, hopes/fears, and power types (coined in run 004)
- *Other:* <name it; add a one-line description>

### Downstream-purpose candidates (pick one, several, or none yet)
What does the operator plan to do with the output? Naming this up front helps the engine spot gateway moments and propose off-ramps rather than diverging further.
- *Adversarial* - build a reasoned argument against the claim
- *Decision-oriented* - decide whether to act on the claim.
- **Applicative** - act on what co-varies; carry findings into a downstream context **(selected)**
- *None stated yet* - operator wants to see what the engine-task surfaces before committing to a use
- *Other:* <name it>

## Pre-flight notes (from engine)

Three things make this run distinct from all prior runs:

1. **Role = Evidence, first time.** Every prior run used Claim (001, 002), Question (003, 004), or Assumption (005, 006). Evidence is the last untested initial role. Engine-notes' open question ("Does varying the initial role to Evidence reshape divergence in another distinct way?") is directly in play. The key prediction: Evidence-as-role should pull divergence toward *provenance*, *quality*, and *reach* questions (what does this evidence support, and how far does it go?) rather than *truth* questions (is this assertion correct?). If the divergence looks indistinguishable from a Claim-role run on the same data, that's itself a finding worth recording.

2. **Intent = Evaluative, first explicit use.** P2 (run 002) is the structural neighbor: empirical content + evaluative intent. But P2 used role=Claim. The combination of Evidence + Evaluative should produce an *evidence-quality assessment* - evaluating the strength, provenance, and limitations of the evidence itself - rather than a verdict on whether the underlying claim is true. Watch for collapse: if the loop treats "evaluate this evidence" identically to "evaluate this claim," the role distinction adds nothing.

3. **The seed is a specific data point, not a summary conclusion.** "CDC reported 2,231 confirmed measles cases in 2026 with 93% outbreak-associated" is a concrete, citable, verifiable datum. That's different from every prior seed, which were claims, questions, or assumptions. The specificity may narrow divergence (fewer "what does this term mean?" questions, more "how was this measured?" questions) or it may broaden it (the number is a window into a large epidemiological system).

### Engine-notes beliefs I'm leaning on
- **"Initial role still matters, but its locus-shifting effect is operator-expertise-mediated [medium]"** - Evidence is the untested case. This run tests whether Evidence produces a distinct divergence shape.
- **"Definitional vs. empirical vs. normative claims behave differently [high]"** - this is empirical evidence; expect divergence to lean toward *Evidence questions*, *Conditions/boundaries*, and *Test-the-assumption*, similar to P2 but reframed around evidence quality.
- **"Cluster by intent, not by category [high]"** - the answer pass should cluster around evaluative questions about the evidence's quality and reach.
- **"Web-search output is a lead, not a citation [high]"** - especially relevant here: the seed cites a specific CDC figure. Web-search can verify and contextualize it, but the engine should not treat search results as ground truth. The operator's familiarity provides an independent check.
- **"Quality gate is at intake, not cleanup [candidate]"** - quality gate defined below; this run can test whether a concrete quality gate at intake improves the prune ratio.

### Borrowed from prior runs
- **P2's structure (run 002)** is a reference point for how evaluative intent shapes divergence and convergence. The role change (Evidence vs. Claim) is the variable being tested. Not importing P2's substantive findings (sleep/exam scores are irrelevant), only its structural shape.
- **No other runs consumed.** This is a fresh seed with no prerequisites.

### Predicted output shape
- **Evidence-quality assessment with provenance and reach.** A verdict on the strength of this specific evidence, what it supports, what it doesn't, and where the data's limitations lie. Prose-dominant with structured findings.
- The evaluative intent predicts a verdict-with-confidence (per P2's shape), but the Evidence role may redirect the verdict from "is this true?" to "how good is this as evidence?"
- The applicative downstream purpose means convergence should name actionable takeaways the operator can carry into conversation.
- Familiar operator means the prune *could* carry analytical weight (cf. P7), but this isn't Decision-oriented, so the mechanism may differ. Watch for it.

### Predicted gateway intents
- *Conditional/empirical* - under what conditions does this evidence hold? (narrower: which populations, which time windows?)
- *Decision-oriented* - what should I do about this? (vaccination advocacy, travel precautions, policy recommendations)
- *Adversarial* - build the case that this evidence is misleading or being misused
- *Synthetic* - map the broader measles-risk landscape this evidence sits within

### What could go wrong
- The loop collapses to P2 behavior (treats Evidence like Claim) and the role distinction adds nothing. That's a finding worth recording, not a failure.
- The specificity of the datum narrows divergence so much that the loop produces a thin evidence-quality checklist rather than genuine reframing. If this happens, the answer-pass interactions will be weak.
- Fake evaluative: the loop produces an opinion about measles policy rather than evaluating the evidence itself. The applicative downstream purpose may pull this way; watch for it.

### Quality gate for this run
What would make this run *worth doing* vs. wasted?
1. Surfaces at least one way the Evidence role produces different divergence than Claim would have.
2. Produces an actionable takeaway the operator can carry into a conversation.
3. Provenance work includes at least one source the operator can subscribe to for future data updates.

## Diverge - Round 1 questions

Tag questions by category. The categories below are *suggestions from prior runs*, not a fixed list. Skip ones that don't fit, invent new ones if needed. Note any new categories at the bottom of this section.

Operator: cross out junk (`~~strikethrough~~` or ❌), star (★) what's worth pursuing, add anything missing.

> **Engine note on the Evidence frame.** P2 (run 002, role=Claim) diverged toward *is-this-true* questions: parse the terms, hunt confounders, size the effect, find the provenance of the *assertion*. This run holds the datum's approximate truth loosely fixed and instead asks what a Claim run mostly skips: which pipeline produced the number, how good it is *as a measurement*, and what inference it *licenses*. To make the contrast auditable I invented three categories - **Provenance**, **Quality of the measurement**, **Reach / warrant** - and flagged inline (`[Evidence-frame]`) where a question is reshaped by the role rather than shared with a Claim run. If these three categories turn out to be where the starred cluster lives, that is the run's answer to "does Evidence diverge differently than Claim?"

Numbering runs 1-26 in a single sequence (run 002 style) so the prune can reference by number.

### Probe the terms (what must be true for this datum to even parse?)
* 1. "Confirmed" - by what case definition? The CDC/CSTE classification counts a case as confirmed if lab-confirmed *or* epi-linked to a lab-confirmed case. Does the 2,231 fold in epi-linked confirmations, or lab-only? `[Evidence-frame: a Claim run asks "are there really 2,231?"; here the question is "what counting rule minted this number?" - the datum's meaning is downstream of the classification pipeline.]`
2. "Cases in 2026" - indexed by symptom-onset date, report date, or MMWR week? And is 2,231 a full-year figure or year-to-date as of the run date (2026-07-11, i.e. mid-year)? A YTD count and an annual count are different pieces of evidence wearing the same sentence.
❌ 3. "93% outbreak-associated" - CDC defines an outbreak as ≥3 epidemiologically-linked cases. Is the 93% taken over all 2,231, or over some sub-denominator (e.g. confirmed-only, or cases with complete investigation)? The denominator is load-bearing.
❌ 4. "CDC reported" - reported *where*? A weekly surveillance webpage, an MMWR article, a press statement, an interactive dashboard? The venue sets the evidence's authority, its revisability, and whether it is even citable.

### Provenance (NEW) - where did this evidence come from, and can the operator trace and subscribe to the pipeline?
❌ 5. What surveillance chain produced this? (Clinician/lab → state & local health department → NNDSS → CDC national count.) Every hop can drop, add, or reclassify cases; knowing the chain tells you where the number is soft.
* 6. Is there a canonical, regularly-updated CDC source the operator can *subscribe to* for future updates - the "Measles Cases and Outbreaks" page, MMWR, an email/RSS alert? `[Directly serves quality gate #3: leave the run with a subscribable source, not just a snapshot.]`
❌ 7. How often is the count updated and revised, and where are revisions logged? A number you'll quote in conversation needs a "last updated on ___" and a "provisional, subject to revision" caveat attached.
* 8. Does 2,231 reconcile with independent trackers (individual state dashboards, WHO/PAHO regional counts, academic/newsroom aggregators)? Agreement raises confidence; divergence usually exposes a definitional mismatch rather than an error.

### Quality of the measurement (NEW) - how good is the datum *as a measurement*?
❌ 9. Completeness / under-ascertainment: how many true infections never become confirmed cases? Measles is aggressively reportable, but mild, atypical, or within-cluster secondary cases in under-vaccinated communities can be missed. `[Evidence-frame: a Claim run asks "is the number too high?"; this asks "is the number systematically too low, and by a knowable amount?"]`
❌ 10. Confirmation-method mix (PCR vs. serology vs. epi-link only): in a low-prevalence setting serology carries a higher false-positive rate, so the method mix bounds how much weight the count can bear.
11. Denominator and baseline: 2,231 against what population, over what window, and versus which reference points (post-2000 elimination-era baselines, the 2019 spike, the 2025 surge)? A bare count is weak evidence for any *comparative* statement.
12. Is the 93% robust or fragile - does it hinge on one large outbreak? If a single cluster supplies most linked cases, "93% outbreak-associated" is really "one dominant outbreak + background," which reads very differently in conversation.

### Reach / warrant (NEW) - what does this evidence support, and how far?
* 13. What claim does this datum actually license? "93% outbreak-associated" warrants "spread is driven by clustered transmission in under-vaccinated pockets," not "measles is endemic again" or "the vaccine is failing." `[Evidence-frame: THE Evidence-role question. A Claim run tests whether the seed is true; the Evidence run asks which inferences the datum underwrites and where over-reach starts.]`
14. What does it explicitly *not* support? The count alone is silent on severity (hospitalizations, deaths), on the vaccination status of cases, and on elimination status. Naming the reach limits is the guard against downstream misuse.
❌ 15. Does "93% outbreak-associated" bear on US measles *elimination* status? Elimination = no continuous transmission >12 months; a high outbreak-associated fraction is relevant evidence but not by itself decisive. Where exactly does this datum sit in that argument?
❌ 16. How far does a single year generalize - spike or trend? One year's count can't separate a step-change from noise without the multi-year series behind it; the datum's reach in time is short.

### Conditions / boundaries (when does this datum mean something alarming, and when is it just what elimination-era measles looks like?)
17. In a true elimination setting, nearly all cases *should* be import-linked / outbreak-associated. So is 93% a red flag, or roughly the expected texture of measles in an elimination-era country? The interpretation flips on this.
* 18. Which populations and geographies drive the 2,231 - a few under-vaccinated communities, or a broad distributional shift? The answer changes what the evidence implies for the operator's specific conversation.

### Competing / nuanced claims
19. Rival read: part of the year-over-year rise reflects intensified surveillance and reporting during an active outbreak year, not only more true transmission. Ascertainment can inflate cross-year comparisons.
❌ 20. Rival read: "outbreak-associated" may be partly an artifact of case-linkage *practice* - investigators link aggressively during active outbreaks - so 93% could overstate genuine chained transmission relative to sporadic importation.

### Test-the-assumption / self-checks
21. Assumes CDC's 2,231 is *the* authoritative count. Provenance Q5-Q8 test this. `[dependency: Q21 waits on the Provenance cluster.]`
22. Assumes "confirmed" and "outbreak-associated" mean what the operator assumes. Probe-the-terms Q1, Q3 test this. `[dependency: Q22 waits on Q1, Q3.]`
❌ 23. Where did the *operator* encounter this exact framing (the "2,231 / 93%" pairing)? A CDC page read directly, a news summary, a social post? Provenance of the operator's own exposure changes how much to trust the phrasing before repeating it. `[cf. run 002 Q22 - but reframed: not "where did the claim come from?" but "where did *my copy* of the datum come from, and did a hop distort it?"]`

### Generative (what does this datum let the operator do?)
❌ 24. Can this anchor a "community MMR coverage is the lever" conversation? If the bulk is outbreak-associated in under-vaccinated clusters, the actionable message is coverage in those pockets, not individual-level alarm.
25. Does it set up a lightweight monitoring habit - subscribe to the CDC page (Q6) and watch two leading indicators over time: the case-count trajectory and the outbreak-associated fraction?
26. What's the single sentence the operator could say in conversation that is *fully warranted by this datum and nothing more*? (Forces the reach limits from Q13-Q14 into a shippable form.)

### New categories invented this run
- *Provenance*: where the evidence physically came from (surveillance chain), whether there's a subscribable canonical source, revision cadence, and cross-source reconciliation. Distinct from run 002's single "where did the claim come from?" probe - here provenance is a whole cluster because the seed *is* a datum, not an assertion.
- *Quality of the measurement*: case-definition mix, completeness / under-ascertainment, confirmation method, denominators/baselines, and the fragility of the 93% figure. Evaluates the number *as a measurement instrument*, not as a proposition.
- *Reach / warrant*: what inference the datum licenses and where over-reach begins. This is the distinctively Evidence-role category - a Claim run has no natural home for it because a claim is already pitched at a single proposition, whereas a datum fans out into many candidate inferences of varying warrant.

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

- Pass 1 - I tried to ❌ questions I'm unlikely or unable to use the answers to
- Pass 3 - The dependencies I see are soft, and already called out

## Answer pass - Round 1

Cluster of 3-5 questions chosen *because they share an intent*, not because they're spread across categories. List which questions and why this cluster.

**Cluster:** Q?, Q?, Q?
**Why this cluster:** <one sentence tying back to the seed's intent>

### A? - <short label>
...

### A? - <short label>
...

(...continue for each answer in the cluster.)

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
