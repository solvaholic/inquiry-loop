# Run 002 - "Students who sleep 8+ hours score higher than those who sleep <6"

- **Date:** 2026-05-23
- **Operator:** @solvaholic
- **Engine:** Copilot CLI (Claude Opus 4.7)

## Seed
- **Statement:** Students who sleep at least 8 hours per night score higher on exams than those who sleep less than 6 hours.
- **Initial role:** Claim
- **Intent:** Not yet specified. Engine will diverge with intent un-set and flag where intent would have changed the questions. (This is itself a test of the "direction" design note from run 001.)

## Pre-flight notes (from engine)
Unlike run 001, this is an empirical claim with a clear shape: a comparison between two groups (≥8h, <6h) on a measurable outcome (exam scores). That means questions can be evaluated against actual research, and "answering" will involve real evidence-gathering, not just naming positions.

Things I'm watching for vs. run 001:
- Do the question *types* look the same, or does empirical-ness reshape them?
- Does the answer pass want to web-search? If yes, what does it pull back?
- Do answers still talk to each other in clusters, or do they stand alone?

## Diverge - Round 1 questions

Tagged by type. Operator: cross out junk, ★ what's worth pursuing.

### Probe the terms (what must be true for this to even parse?)
1. * "Students" - which? K-12, undergrads, grad students, professional-program students? The relationship may differ by age, exam type, and stakes.
2. * "Sleep at least 8 hours" - over what window? Average per night across a term? The night before? Habitual? Self-reported or measured?
3. * "Score higher" - on average? At the median? Per-student improvement? Is this a between-groups statement or a within-student dose-response?
4. * "Exams" - low-stakes quizzes, course finals, standardized tests, professional licensure? The cognitive demand and the relevant memory systems differ.
5. * Is this a *causal* claim (sleep → scores) or merely a *correlational* one? The English is ambiguous and the answer reshapes everything below.

### Conditions / boundaries (when is this true, when isn't it?)
6. ❌ Does the effect hold across exam types - recall-heavy vs. reasoning-heavy vs. performance-based?
7. * Does it hold across age groups? (Teens have a circadian shift; the same "8 hours" maps to different real sleep windows.)
8. * Are there confounders that explain the gap without sleep being causal - SES, study habits, mental health, substance use, employment hours?
9. * Is there a dose-response curve, or a threshold? Is 8 vs. 6 a meaningful contrast or an arbitrary one (e.g., is 7 nearly as good)?
10. ❌ Are there *costs* to 8+ hours that the claim ignores? Time displacement from studying, for instance.

### Evidence questions (what would settle this?)
11. ❌ What RCTs exist? Sleep is hard to randomize, but partial-sleep-restriction studies in students do exist.
12. * What large observational studies exist with good controls (longitudinal, within-student variation)?
13. * What's the effect size in the strongest studies - small, medium, large? "Higher" is doing a lot of work.
14. * Are there meta-analyses or systematic reviews? What do they conclude?
15. ❌ Is there a registered-report or pre-registered study that found the effect (vs. the messier observational literature)?

### Competing / nuanced claims
16. * "Sleep *consistency* matters more than total hours." (Variability hypothesis.)
17. ❌ "It's not sleep, it's everything that correlates with getting enough sleep." (Confounder hypothesis.)
18. * "Sleep helps memory *consolidation*, so it matters most for material learned the day before - not chronic 8h vs. 6h." (Mechanism-narrows-claim.)
19. * "The effect is real but small enough to be swamped by individual differences in real-world settings." (Effect-size-deflation.)

### Test-the-assumption / self-checks
20. * Assumes the comparison is between *otherwise similar* students. In real data, students who sleep 8h are systematically different from those who sleep <6h.
21. ❌ Assumes "score higher" is the right outcome. Sleep might affect attendance, engagement, or learning *without* moving exam scores, or vice versa.
22. * Where did this claim come from? A specific study? A popular-press summary? A meta-analysis? Provenance changes how to weight it.

### Intent-sensitive notes (engine flagging where intent would have steered)
- ❌ A**If intent = "decide whether to prioritize sleep before my exam":** Q11, Q18, and Q9 dominate. Q1-4 mostly don't matter to the operator.
- * **If intent = "evaluate this as a research claim":** Q5, Q12, Q14, and Q20 dominate. Q1-4 matter a lot.
- ❌ A**If intent = "argue against this":** Q8, Q17, Q19, and Q20 dominate. Confounders and effect size are the attack surface.
- ❌ A**If intent = "understand the mechanism":** Q18, Q6, and Q7 dominate. Empirical magnitude matters less than which cognitive systems are involved.

Same 22 questions, four very different relevance rankings. Strong evidence that "intent" belongs in the seed.

## Operator notes / prune
- "Probe the terms": These are all in scope for applying critical thinking to the claim. 1-5 should all be answered in cited research documentation. While we're diverging, I want to notice if more than one study has gathered data that could correlate sleep and scores. (22 asks that directly.)
- "Conditions / boundaries": 6 seems to depend on 2. Value of answering 10 (and 9?) depends on direction. Thinking about 7 and 8, I'm immediately curious about demographics of the sample set and what other correlations (apart from sleep hrs) emerged.
- "Evidence questions": Answering 12-14 could begin to address my demographic and other-correlation interests.
- "Test-the-assumption": I'd put off 21 until answering others, especially 8 and 20.
- "Intent-sensitive notes": This is so insightful. I look forward to putting it to use. Another intent the user may have: Learn from data what factors (in addition to sleep) are likely to affect their own learning performance.

## Convergence so far
None - first diverge step.
