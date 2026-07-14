# JEPA architecture lens

A design-lens note: what happens when you read inquiry-loop through Yann LeCun's proposed architecture for autonomous intelligence, and where the analogy is tight, where it's loose, and where it breaks in a way that's informative.

**Status: this is a lens, not a finding.** Unlike `engine-notes.md` (beliefs sourced from runs) and `seed-patterns.md` (operational patterns), nothing here is evidence about how the loop behaves. It's an analogy we're trying on to see what it illuminates. Don't tag its claims [high]/[medium]/[candidate]; those tags are for run-sourced beliefs. If the lens ever *predicts* a loop behavior that a run then confirms or refutes, that belief belongs in `engine-notes.md`, not here.

## First, a naming correction

The two things below are often conflated (including in the secondary article that prompted this note). They're different, and the difference matters if we want to credit them honestly.

1. **"A system architecture for autonomous intelligence"** - LeCun's proposal of **six modules**: configurator, perception, world model, cost, actor, short-term memory. This is the whole agent. It is *not* called JEPA.

2. **JEPA (Joint Embedding Predictive Architecture)** - *one element inside* that architecture, specifically the design of the **predictive world model** module. LeCun: "One key element of a solution is the Joint Embedding Predictive Architecture (JEPA)." Its parts are an encoder (input `x` and target `y` to abstract representations `s_x`, `s_y`), a predictor (predict `s_y` from `s_x`), a latent variable `z` (information in `s_y` absent from `s_x`), and a training objective that keeps representations informative while making `s_y` predictable from `s_x`. Stacking JEPAs gives **Hierarchical JEPA (H-JEPA)** for multi-scale, longer-horizon prediction.

So: **JEPA is roughly "the world model." The six modules are roughly "the whole agent." JEPA is a component, not the container.** We map inquiry-loop to the full six-module architecture and call out the world-model core as the JEPA-proper part.

## Why the analogy is more than cosmetic

JEPA's founding move is to operate in *abstract representation space* rather than on raw input: encode only what matters, drop irrelevant detail, predict in the space of representations. inquiry-loop makes the humanities version of the same bet. It refuses to treat statements as true/false propositions and instead encodes each one by *how it functions* - Claim / Evidence / Assumption / Question. That role-tagging is an encoder producing an abstract representation; the prune is the "drop irrelevant detail" step. Both systems bet the useful structure lives one layer above the surface content.

## Component mapping

inquiry-loop as the six-module autonomous-intelligence architecture, with the JEPA-proper core marked:

| Autonomous-intelligence module | inquiry-loop analog | Anchor in the notes |
|---|---|---|
| **Configurator** (preconfigures every other module per task) | The **seed**: intent + role + downstream purpose + operator stance | "Intent belongs in the seed [high]" - same claim diverges differently per intent |
| **Perception** (encode signals to current world state; configurator primes what's relevant) | **Intake + pre-flight**: assign role, name expectations, borrowings, watches | Pre-flight names what it expects, what it's borrowing, what it's watching for |
| **World model** (estimate missing info; predict plausible futures) - *JEPA-proper* | **Diverge + answer pass**; the **meta-edges** are its predicted relations | *reframes, deflates, aliases, dissolves, co-produces* = predicted relationships between interpretations |
| &nbsp;&nbsp;↳ encoder (`x` to `s_x`) | role assignment + the prune's drop step | Evidence role opens the provenance/quality/reach lens a Claim lacks |
| &nbsp;&nbsp;↳ predictor (`s_x` to `s_y`) | diverge, then answer a cluster and watch reframings | "Answers in a cluster reframe each other [high]" |
| &nbsp;&nbsp;↳ latent `z` (unobserved info, varied for plausible futures) | the alternative **readings/interpretations** explored per node | "encodes compatibility between *interpretations*, not just statements" |
| **Cost** (intrinsic, hard-wired + critic, trainable) | **Quality gate** (hard-wired intake criteria) + **confidence tags** (learned) | quality gate = "1-3 concrete criteria"; [high]/[medium]/[candidate] = learned cost estimates |
| **Actor** (propose action sequence that minimizes future cost) | **Prune choices + cluster selection + converge** | star 3-5, order rounds, pick output shape |
| **Short-term memory** (track current + predicted world state and costs) | the **run note** (one markdown file) | |
| **Training objective / regularized loss** | **process-observations**: reconcile pre-flight expectation vs. actual, update notes | every run updates `engine-notes.md` with a confidence delta |
| **Anti-collapse regularization** | "don't lock the picker," "resist formalizing," distinct output shape per intent | six intents to six output shapes; refusal to collapse everything to one embedding |
| **Hierarchical JEPA** (stacked, multi-scale, longer horizon) | **sequences of runs** (P3 to P4) and **round-level clustering** | "sequences of runs can do work a single run cannot"; attribution to moderation to identification |

One structural nuance worth stating plainly: `engine-notes.md` + `seed-patterns.md` together are the **trained world model plus trained critic** - the part that persists and improves across runs. The run note is short-term memory; the notes files are the weights.

## Diagram 1: the six-module loop, overlaid on a run

```mermaid
flowchart TB
    subgraph CFG["CONFIGURATOR = Seed"]
        S["role + intent + downstream purpose + operator stance"]
    end
    subgraph PER["PERCEPTION = Intake + Pre-flight"]
        P["assign role; name expectations, borrowings, watches"]
    end
    subgraph WM["WORLD MODEL = Diverge + Answer pass (JEPA-proper)"]
        D["diverge: generate questions by category"]
        A["answer cluster; watch reframings; meta-edges = predicted relations"]
        D --> A
    end
    subgraph COST["COST = Quality gate + confidence tags"]
        IC["intrinsic: quality-gate criteria (hard-wired)"]
        CR["critic: engine-notes confidence tags (trained)"]
    end
    subgraph ACT["ACTOR = Prune choices + Converge"]
        AC["star 3-5, order rounds, choose output shape"]
    end
    subgraph MEM["MEMORY"]
        STM["short-term: the run note"]
        LTM["long-term / trained: engine-notes + seed-patterns"]
    end

    S --> P --> D
    A --> COST
    COST --> AC --> MEM
    MEM -. "process-observations updates the config priors" .-> S
```

## Diagram 2: the JEPA-proper core (encoder / predictor / latent z / loss)

```mermaid
flowchart LR
    X["seed statement (x)"] --> EX["role-encoder to s_x (abstract representation)"]
    Z["latent z = alternative readings"] --> PRED
    EX --> PRED["predictor = diverge + answer"]
    PRED --> SY["predicted relations (s_y-hat): reframes / deflates / aliases / dissolves"]
    OBS["actual run behavior (s_y)"] --> LOSS["loss = pre-flight expectation vs. observed, then update notes"]
    SY --> LOSS
    LOSS -. "anti-collapse: distinct output shape per intent" .-> PRED
```

## Diagram 3: Hierarchical JEPA = sequences of runs

```mermaid
flowchart LR
    R1["Run 1 / round 1 (a JEPA)"] -->|"named consumption in pre-flight"| R2["Run 2 / round 2 (a JEPA)"]
    R2 -->|"cross-round edges (aliases, dissolves)"| R3["Run 3 / round 3 (a JEPA)"]
    R3 -.->|"abstraction rises, time-scale lengthens"| TOP["higher-level world model (accumulated beliefs)"]
```

## Where the analogy breaks - and why that's the useful part

The mismatches say what inquiry-loop deliberately is *not*.

1. **The actor is a human-engine hybrid, not autonomous.** LeCun's actor optimizes an action sequence on its own. inquiry-loop's actor is split between operator and engine, and *operator stance* (familiar / weakly-held / unfamiliar) is a first-class variable that relocates where analytical work happens (P7 vs. P7'). The autonomous-intelligence architecture has no equivalent of "the actor's prior expertise reconfigures the whole loop." That asymmetry is the "augment, don't bypass" thesis showing up as structure.

2. **Cost is inverted.** LeCun's agent minimizes predicted cost to reach a decision efficiently. inquiry-loop's dominant cost is *premature convergence*: "resist formalizing until the prose breaks," converge only when structural fullness and interpretive stability are both high. It optimizes for keeping the map open, not for collapsing to an action.

3. **The latent `z` is the deliverable, not a nuisance.** JEPA varies `z` to *handle* uncertainty en route to one prediction. inquiry-loop treats the spread of interpretations as the output - the meaning-map, the axis-map. The result often *is* the distribution over `z`.

If those three hold up, the honest one-liner is: **inquiry-loop is shaped like LeCun's autonomous-intelligence architecture; its world-model core - where questions become relationships between interpretations - is JEPA-shaped; and it differs by splitting the actor with a human, inverting the cost toward openness, and treating the latent spread as the product.**

## What the lens might predict (to test in real runs, not assert here)

- If the world model is JEPA-shaped, the meta-edge vocabulary in `engine-notes.md` should keep behaving like *predicted relations between representations* rather than truth-values. So far it does (*reframes*, *aliases*, *co-produces* are all representation-level). A run that produced a purely truth-functional edge would be counter-evidence.
- If sequences-of-runs are H-JEPA-shaped, higher rounds should make *longer-horizon, more abstract* predictions than lower ones - matching the "decide one level up [medium]" move. Watch whether that move is the abstraction ladder or just an engine tic (already an open question in `engine-notes.md`).
- If the notes files are the "trained weights," their confidence tags should behave like a critic: drifting with evidence, occasionally overconfident (the notes already flag in-engine self-report as overconfident). That's the critic being imperfectly trained.

These are conjectures the lens generates, not beliefs. Promote any that a run actually tests.

## Sources and credit

- **Primary source (both the six-module architecture and JEPA):** Yann LeCun, Meta AI, "Inside the Lab" (Feb 23, 2022), previewed in the Meta AI blog post ["Yann LeCun on a vision to make AI systems learn and reason like animals"](https://ai.meta.com/blog/yann-lecun-advances-in-ai-research/), and expanded in his position paper *A Path Towards Autonomous Machine Intelligence* (2022).
- **Secondary explainer that prompted this note:** Turing Post, ["JEPA: Joint Embedding Predictive Architecture"](https://www.turingpost.com/p/jepa) - a useful walkthrough (and source of the I-JEPA / V-JEPA / VL-JEPA framing), but note it files the six autonomous-intelligence modules under a "JEPA Architecture" heading. This note keeps the two separate on purpose: the six modules are the autonomous-intelligence architecture; JEPA is the world-model element within it.
