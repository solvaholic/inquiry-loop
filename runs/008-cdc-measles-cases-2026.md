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

**Cluster:** Q1, Q6, Q8, Q13, Q18
**Why this cluster:** All five aim at a single sub-intent - *how trustworthy is this datum, and exactly what does it license the operator to say?* - which is the provenance+reach axis the Evidence role opened. Q1 (what counting rule minted the number) and Q6/Q8 (canonical source + independent reconciliation) establish provenance; Q13 (what the datum licenses) and Q18 (where the cases actually are) establish reach. The pair feed the Applicative purpose directly: a sentence you can defend and a source you can cite.

> **Web-search discipline (engine-notes: "output is a lead, not a citation"):** the figures below were surfaced by web search and corroborated across CDC + independent trackers, but the operator should re-pull the CDC page before quoting a live number. Treat every specific count here as *last-seen*, not *fixed*.

### A1 - What counting rule minted "2,231"? (Q1)
"Confirmed" is the CDC/CSTE surveillance category, and it is an **OR**: a case counts as confirmed if it is *lab-confirmed* (viral isolation, RT-PCR, measles IgM, or a significant IgG rise) **or** if it meets the clinical definition **and** is *epidemiologically linked* to another confirmed case. Clinical-only cases with neither lab nor link are "probable" and are **not** in the 2,231. Two consequences that matter for how the datum behaves as evidence:

1. In an outbreak, confirmation shifts toward *epi-link*. Once a lab-confirmed index case anchors a cluster, subsequent clinically-compatible, exposure-linked cases are confirmed by linkage rather than by fresh lab work. So an outbreak-heavy year is, by construction, an **epi-link-heavy** count. The number is not "2,231 independent laboratory positives."
2. This makes the count *directionally conservative on false positives* (the linkage requirement is strict) but it entangles the confirmation method with the outbreak-association metric - see the interaction with A13.

### A6 - Is there a subscribable canonical source? (Q6) - **serves quality gate #3**
Yes. The canonical CDC source is **"Measles Cases and Outbreaks"** at `https://www.cdc.gov/measles/data-research/index.html`, refreshed **weekly** (data current as of noon Thursday, posted that week). That cadence is itself part of the provenance: any number you quote should carry a "*as of [Thursday date], provisional*" caveat, because the page revises as investigations close. For a lower-effort subscription, the **JHU International Vaccine Access Center / CSSE U.S. Measles Tracker** (`publichealth.jhu.edu/ivac/resources/us-measles-tracker`) mirrors the national total and adds county-level and MMR-coverage overlays. Recommendation: subscribe to *both* - CDC for the authoritative headline, JHU for granularity and as an independent cross-check (A8).

### A8 - Does 2,231 reconcile with independent trackers? (Q8)
Yes, within reporting-lag noise. As of early July 2026 the JHU tracker showed ~2,184 (as-of July 2) against CDC's 2,231 (as-of ~July 9) - a gap of a few dozen fully explained by different cutoff dates and the state→national reporting lag, **not** a definitional disagreement. Media/state aggregators (e.g. Mappr) sit in the same band (~2,100 late June). State health-department dashboards run *ahead* of the national count between federal updates. Convergence across independent pipelines raises confidence that 2,231 is a real signal, not an artifact of one office's method. The residual caveat: these trackers are not fully independent - JHU and aggregators ingest CDC/state feeds - so agreement is partial corroboration, not triangulation from disjoint sources.

### A13 - What does the datum actually license? (Q13) - **the Evidence-role question**
"2,231 confirmed, 93% outbreak-associated" warrants a **specific, bounded** inference: *US measles in 2026 is being driven by clustered transmission in under-vaccinated communities, not by diffuse background spread.* The 93% (2,082/2,231, outbreak = ≥3 linked cases, 32 outbreaks) is the load-bearing part - it says the cases chain together. What the datum does **not** license, and where a conversation will over-reach:
- **Not** "measles is endemic again" - elimination status turns on *continuous* transmission >12 months, which this count alone can't establish (that was struck Q15, correctly deferred).
- **Not** "the vaccine is failing" - outbreak-association in low-coverage pockets points the other way (coverage gap, not vaccine failure); national MMR kindergarten coverage at ~92.5%, below the 95% herd threshold, is the mechanism.
- **Not** anything about **severity** - the count is silent on hospitalizations and deaths (struck-but-noted Q14).
- **Not** a **trend** on its own - 2026 YTD (~2,231) already rivals 2025's full-year (~2,289), which *suggests* escalation, but one-plus years can't separate step-change from surveillance intensity without the multi-year series.

### A18 - Where are the cases? (Q18)
Heavily concentrated. Two states - **South Carolina (>600)** and **Utah (>400)** - account for roughly **half** of the national total, across ~42 jurisdictions and 32 outbreaks. This is the geographic face of the 93%: "outbreak-associated" cashes out as "a small number of large clusters in specific under-vaccinated communities," not a broad distributional shift. For the operator's downstream conversation this is the single most useful reframing: the risk story is *local and coverage-driven*, which changes the actionable message from individual-level alarm to community-coverage attention.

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

**A1 → A13: *co-produces* (candidate new edge).** This is the run's sharpest interaction and the clearest evidence for quality gate #1. A1 established that in an outbreak, cases are confirmed *by epidemiologic linkage*. A13's headline metric is "93% outbreak-associated." But being **epi-link-confirmed** and being **outbreak-associated** are, in an outbreak setting, nearly the *same act of classification viewed twice* - a case is linked to a cluster, which both confirms it and marks it outbreak-associated. So the 93% is not fully independent evidence *of* clustered transmission; part of it is the counting method reporting on itself. The transmission really is clustered (A18 corroborates from a disjoint angle - geography), but the *specific figure* is mildly inflated by construction and should be quoted as "the vast majority" rather than defended to the point. This edge isn't *deflates* (A13 still stands) and isn't *reframes* (the meaning is stable); it's that one answer reveals a **shared mechanism** producing another answer's headline number. Proposing **co-produces**: *answer X shows that the measurement pipeline in answer Y partly generates Y's own metric, so the metric is less independent than it appears.* A Claim run has no path to this - it would test whether 93% is *true*, never notice that the confirmation method and the metric share machinery.

**A18 → A13: *makes-central* + partial triangulation.** A18 (two states = half the cases) turns A13's abstract "clustered transmission in under-vaccinated pockets" into a concrete, checkable fact, and does so from a *different* data axis (geography, not linkage). That geographic concentration is the independent corroboration that A1→A13 warned the 93% couldn't fully supply on its own. Net: the inference in A13 survives, but its warrant now rests on A18 (geography) more than on the 93% (linkage), because the 93% is partly self-referential.

**A8 → A6: *operationalizes*.** A8 converts "which source should I trust?" (A6) into a concrete monitorable practice: watch CDC for the headline, cross-check JHU, and treat a >few-dozen divergence as a *definitional-mismatch alarm* rather than an error. This is the run-005-style *operationalizes* edge - turning a choice into a monitoring habit - and it directly builds the struck-but-live Q25 monitoring idea.

**A6 → A13: *contextualizes*.** The weekly-revision cadence (A6) reframes what A13's numbers *are*: provisional readings on a moving series, not final facts. Any warranted sentence (below) has to carry the "as-of, provisional" frame, or it over-claims precision the pipeline doesn't offer.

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

### Verdict: this is strong evidence for a narrow claim, weak evidence for a broad one.

**As a measurement, the datum is high-quality:** authoritative pipeline (CDC/CSTE surveillance → NNDSS), a canonical weekly-updated source (A6), and independent-tracker agreement within reporting-lag noise (A8). Confidence in the *number*: **high** (with the standing "provisional, as-of-Thursday" caveat).

**As support for an inference, the reach is bounded and the 93% is slightly softer than it looks:**
- **Warranted (high confidence):** 2026 US measles is driven by clustered transmission in under-vaccinated communities, concentrated heavily in a few states (SC, Utah ≈ half). The community-coverage gap (~92.5% MMR, below the 95% threshold) is the mechanism.
- **Partly self-referential (moderate confidence):** the precise "93%" figure is co-produced by the epi-link confirmation method (A1→A13); quote it as "the overwhelming majority," not as a hard independent statistic. Geography (A18) carries the clustered-transmission inference more reliably than the linkage percentage does.
- **Not warranted by this datum alone:** endemicity/loss-of-elimination, vaccine failure, or any severity claim.

**What would change the verdict:** a large single outbreak dominating the linked-case count (would further soften the 93%); a divergence >a few dozen between CDC and JHU that survives the reporting lag (would signal a definitional shift); or a multi-year series showing 2026 is a plateau rather than an escalation.

### Shippable, fully-warranted sentence (answers the struck-but-live Q26)
> "As of early July 2026, CDC counts about 2,231 confirmed measles cases for the year - already near all of 2025 - and the overwhelming majority are tied to outbreaks in a handful of under-vaccinated communities, with South Carolina and Utah alone making up roughly half. It's a community-vaccination-coverage story, not a sign the vaccine is failing. (Figures are provisional; CDC updates weekly.)"

That sentence carries the number, the reach limit, the mechanism, and the caveat - and nothing the datum doesn't support.

## Open questions / off-ramps
- **Q11/Q12 (deferred):** the denominator/baseline comparison and the fragility test (does one outbreak dominate the 93%?). Q12 is the natural Round 2 - A1→A13 flagged that a single dominant cluster would further soften the percentage. Worth a short answer-pass if the operator will lean on the 93% in a contested conversation.
- **Q14/severity (struck but live):** the count is silent on hospitalizations/deaths. If the downstream conversation is about *risk to individuals*, that gap needs a second datum (severity/complication rates) the seed doesn't provide. Gateway to a **Conditional/empirical** run.
- **Q17 (deferred):** "in a true elimination setting, most cases *should* be import/outbreak-linked" - is 93% alarming or just the expected texture? A genuinely good reframing question left unpursued; gateway to an **Interpretive** run on what "outbreak-associated" *means* against an elimination baseline.
- **Gateway intents noticed:** *Decision-oriented* (what should I actually advocate?), *Adversarial* (build the case that 2,231/93% is being misused in either direction), *Synthetic* (map the full measles-risk landscape). The Applicative purpose was met without needing them.

## Process observations vs. prior runs
- **Quality gate #1 met - Evidence *does* diverge differently than Claim.** The whole starred cluster lives in the Evidence-frame categories (Provenance: Q6, Q8; Reach: Q13) plus the reframed Q1 ("what counting rule minted this?" not "is it true?"). A Claim run (P2) would have starred confounders and effect-size questions. The decisive artifact is the **A1→A13 *co-produces* interaction**, which is only reachable when the datum's *measurement pipeline* is a first-class object of inquiry - which is exactly what the Evidence role makes it. **Recommend promoting engine-notes' "Evidence: still untested" to a [medium] finding.**
- **New candidate meta-edge: *co-produces*** (A1→A13). Distinct from *deflates* (the answer survives), *reframes* (meaning is stable), and *constrains-the-decidability* (decidability is fine). The criterion is *metric independence*: one answer shows another answer's headline metric is partly generated by its own measurement method. Add to `engine-notes.md` as [candidate], watch-flagged, on the next run that evaluates a datum.
- **Two Evidence-role runs now exist.** Run 009 (fluoridated water, Evidence + Conditional/empirical, Adversarial) landed on main in parallel. Not consumed here - different intent - but it is the natural comparison for "does the Evidence role behave consistently across intents?" A future note should reconcile whether 009's divergence also pulled toward provenance/quality/reach, or whether the Evaluative intent (not the Evidence role) is what produced the three invented categories. **This run cannot separate role-effect from intent-effect on its own; 008+009 together might.**
- **Familiar operator, but prune did *not* carry analytical weight (unlike run 005).** The operator's prune was strike-and-star only, with an explicit note that dependencies were "soft, already called out" and no inline constraints. This is *prune-as-prioritization* (run 006's pattern), even though the operator is familiar with the domain. **This mildly complicates the "prune-as-analytical-center is operator-expertise-mediated" belief:** expertise is necessary but not sufficient; the *intent* has to invite discharging self-checks (Decision-oriented/Assumption does; Evaluative/Evidence apparently doesn't). Worth a line in engine-notes: prune-as-analytical-center needs expertise **and** an intent that turns self-checks into constraints.
- **Web-search behaved exactly as the [high] belief predicts:** it corroborated the datum and surfaced the canonical source and reconciliation quickly, but every specific number needs a re-pull before quoting. The provenance cluster (Q5-Q8) was where search earned its keep - consistent with P2's note that provenance is load-bearing for empirical seeds.

## What I'd do next
- **Round 2, one cluster: Q11 + Q12** (baseline comparison + is-the-93%-fragile). It directly hardens or softens the one number the operator will lean on, and A1→A13 already teed it up. Stop there unless the conversation turns adversarial.

### Updates made in notes (done post-run)
Applied to `engine-notes.md` and `seed-patterns.md` in the same branch, and reconciled with run 009 (the parallel Evidence-role run, now merged):
- `engine-notes.md`: (1) role section - added the run 008 Evidence+Evaluative bullet and a reconciled **"Evidence role across runs 008 + 009 [medium]"** block (role opens the provenance/quality/reach lens; engine-task decides whether it's prerequisite or destination); (2) category list - recorded the *Provenance / Quality-of-measurement / Reach-warrant* triad with its 002→007→008→009 convergence lineage; (3) new candidate meta-edge ***co-produces*** (A1→A13, criterion = metric independence, Evidence-role-specific); (4) refined **prune-as-analytical-center** - needs expertise AND an intent that turns self-checks into constraints (008 = familiar operator but Evaluative → prune-as-prioritization); (5) resolved the two Evidence open questions and updated the meta-edge / prune-as-analytical-center follow-ons.
- `seed-patterns.md`: added **P10** (specific datum, role=Evidence, engine-task=Evaluative, downstream=Applicative, familiar operator) and cross-linked it with P9 as the Evidence-role sibling.
- Also implemented run 007's never-applied notes updates (see below).

### Run 007 notes updates (were never applied; implemented now in this branch)
Run 007's process-observations recommended notes changes that were never committed. Applied here for hygiene:
- `engine-notes.md`: added categories *Implied-question surfacing* and the *Provenance* triad (007's contribution folded into the lineage note); added the fifth prune shape **prune-as-question-injection-into-interactions** (Q35); promoted **"decide one level up"** [candidate] → [medium] (007 A28 is the third named sighting; 009's *dissolves* a fourth).
- `seed-patterns.md`: added **P3.1** (comparative-superlative claim, role=Claim, intent=Synthetic - use implied-question surfacing as the first divergence move).
