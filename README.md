# inquiry-loop

A diverge-graph-converge engine for automated research and sensemaking.

Most AI research tools try to give you an answer; this one helps you map the questions. **inquiry-loop** is an experimental inquiry engine that uses a graph workspace to drive automated research and sensemaking. Instead of treating statements as simple true/false propositions, it maps how they function in context - as claims to be tested, evidence to be weighed, or assumptions to be challenged. By running a continuous loop of generating questions, finding evidence, and graphing relationships, it acts as a branching, automated 'Five Whys' designed to augment human critical thinking rather than bypass it.

## Current state: manual prototype

No engine yet. The repo is a deliberately low-tech prototype: each run is a single markdown note in [`runs/`](runs/), driven by an operator working with an LLM in a conversation. The point is to see how the loop *actually behaves* on real seeds before designing schema or code around it.

What's here:

- **[`runs/`](runs/)** - completed runs, one per markdown file. Each run picks a seed (claim, evidence, assumption, or question), names an intent, diverges into questions, prunes, answers a cluster, and observes what reframed what.
- **[`runs/_template.md`](runs/_template.md)** - skeleton for new runs. Intents and categories are suggestions; runs are welcome to invent new ones.
- **[`notes/engine-notes.md`](notes/engine-notes.md)** - what we believe so far about how the loop should behave, sourced from the runs. Each belief is tagged [high] / [medium] / [candidate] by how much evidence supports it.
- **[`notes/seed-patterns.md`](notes/seed-patterns.md)** - operational suggestions for operators: which seed + intent combinations have worked, what they produce, and what they tend to open.

If you're new here, start with [`runs/001-truth-edges-of-attention.md`](runs/001-truth-edges-of-attention.md) for a quick read, then skim [`notes/engine-notes.md`](notes/engine-notes.md) for the headline beliefs.

## How a run works

1. **Seed.** Statement + initial role (Claim / Evidence / Assumption / Question) + engine-task intent (what should the run *do*?) + downstream purpose (what will the operator *do with the output*?) + operator stance (familiar / weakly-held / unfamiliar). The intent split is a [candidate] hypothesis - collapse it if it feels forced for your seed.
2. **Pre-flight.** Engine names what it expects, what it's borrowing from prior runs, and what it's watching for. Includes a quality gate: 1-3 concrete criteria that would make the run worth doing.
3. **Diverge.** Engine generates questions, tagged by category. Operator prunes in passes: strike junk, add inline constraints (if you have expertise), tag dependencies between questions, star 3-5 for the answer cluster, and capture any new questions the prune surfaced.
4. **Answer pass.** Engine picks a cluster of questions that share an intent and answers them together. The interesting behavior shows up *between* the answers.
5. **Converge.** Output shape follows intent and operator stance (verdict, meaning-map, axis-map, stakeholder atlas, precondition-monitoring, decidability-reframe, ...).
6. **Process observations.** What did this run change about how we think the loop should work? Update `notes/engine-notes.md` and `notes/seed-patterns.md`.

The current rule: **resist formalizing until the prose breaks.** Cross-run consumption works by name-reference in pre-flight - no schema, no database, no graph data structure yet.

## Status

Six runs in, the loop has demonstrated:

- Six distinct output shapes, one per intent type observed so far.
- Meta-edges between answers ([medium]: *symmetrizes*, *operationalizes*; [candidate]: *constrains-the-decidability*).
- Four distinct prune patterns, including prune-as-analytical-center (which turns out to be operator-expertise-mediated, not role-mediated - see run 006).
- That the same role+intent can produce mechanically different patterns depending on whether the operator already holds the assumption.

Open questions worth poking at next: see the end of [`notes/engine-notes.md`](notes/engine-notes.md).

## Contributing

It's early. If a seed interests you, copy `runs/_template.md` to `runs/NNN-<short-label>.md`, fill in the seed fields (statement, role, engine-task intent, downstream purpose, operator stance), and run it. The runs are the contribution - the notes update from them.

## License

[MIT](LICENSE).
