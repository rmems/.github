# Raul Cardenas Montoya

I’m an AI engineering student building a four-plus-year independent research and engineering program around spiking neural networks, hybrid AI systems, and reproducible model training. I’m studying at Western Governors University and aiming to graduate in September 2027.

[Website and contact](https://raulcardenasmontoya.me/) · [Limen Neural](https://github.com/Limen-Neural) · [Published Rust crates](https://crates.io/users/rmems) · [All repositories](https://github.com/rmems?tab=repositories)

## Selected work

- **Agoge Forger: when the metric got ahead of the model.** In a 16-case code-repair experiment, raw exact match went from 0/16 for the base model to 10/16 after fine-tuning. After applying the same Markdown fence normalization to both, the scores were 10/16 each. The apparent gain disappeared after normalization, so I don’t treat it as evidence of better repair ability. The [experiment report](https://github.com/rmems/agoge-forger/blob/main/reports/granite-4.1-first-sft/rm760-code-repair-v1-rm760-20260914/report.md) keeps the original result and the follow-up comparisons side by side.
- **Kinetic Signals: a small, testable Rust library.** The [v0.5.0 release](https://github.com/rmems/kinetic-signals/releases/tag/v0.5.0) is a way into my signal-processing work. The [numerical validation PR](https://github.com/rmems/kinetic-signals/pull/76) compares the streaming implementation with a separate reference using double-precision arithmetic on generated inputs.
- **Spikenaut: from telemetry to a spiking model you can inspect.** [Spikenaut-SNN](https://github.com/rmems/Spikenaut-SNN) has model artifacts, replay tooling, and a fixed-point export contract. Those are concrete pieces of the research. They don’t establish validated supervisory behavior or FPGA parity.

## Why there are so many repos

This started as a larger research workspace. I split it up as the pieces took on different jobs: one library encodes signals as spikes, another handles neuron dynamics, and an experiment can use either one without pulling in the whole stack.

This is a four-plus-year independent research program. I work on a few tracks at a time, and I don’t expect every prototype to become a finished project. When I pause an experiment, I try to leave something I can pick up later: a runnable prototype, a test fixture, or notes on what worked and what didn’t. Sometimes a component sits for months before another experiment needs it. When that happens, I can build on what I already learned instead of starting over.

Some pieces are published libraries; others are working experiments or early prototypes. A repo’s place in the map below doesn’t imply an integration is already built.

## Research programs

| Program | What I’m investigating | Where to look |
| --- | --- | --- |
| Synthetic supervision and training | How to build synthetic examples and collect real engineering trajectories, then test whether either helps in a controlled training run. Each input needs its own provenance, license, and policy checks before it can enter training. | [Synthetic Factory](https://github.com/rmems/synthetic-factory) for generation and validation; [Operation Prometheus](https://github.com/rmems/operation-prometheus) for engineering trajectories; [Agoge Forger](https://github.com/rmems/agoge-forger) for training and evaluation. |
| Neuromorphic systems | What a small spiking network can learn about machine state from telemetry over time. The learned model can propose actions; deterministic software keeps control of safety. | [Spikenaut-SNN](https://github.com/rmems/Spikenaut-SNN), its separate [Julia trainer](https://github.com/rmems/SynapticDistill.jl), and reusable Rust components such as [axon-encoder](https://github.com/Limen-Neural/axon-encoder) and [neuromod](https://github.com/Limen-Neural/neuromod). |
| Hybrid models and quantization | Where spiking representations and quantization help, and where they lose fidelity. I want to measure those tradeoffs before treating an approach as reusable. | [Corinth Canal](https://github.com/rmems/corinth-canal) for research runs, [Hybrid Fusion](https://github.com/rmems/hybrid-fusion) for orchestration contracts, and [Engram Parser](https://github.com/rmems/engram-parser) for checkpoint parsing. |

The data work includes separate efforts in [medical education](https://github.com/rmems/medsynth), [tutoring](https://github.com/rmems/AI-ML-SWE-synthetic-tutor), [emotional resilience](https://github.com/rmems/euthymia), and execution-verified code repair. Public artifacts and research prototypes aren’t automatically training-ready. Hosted frontier-model outputs remain research-only under the current project policy.

<details>
<summary>More reusable components and upstream work</summary>

- Graphs and interfaces: [nir-rs](https://github.com/Limen-Neural/nir-rs), [corpus-ipc](https://github.com/Limen-Neural/corpus-ipc), and [synaptic-wiring](https://github.com/Limen-Neural/synaptic-wiring).
- Training and reward primitives: [plasticity-lab](https://github.com/Limen-Neural/plasticity-lab) and [limbic-critic](https://github.com/Limen-Neural/limbic-critic).
- Checkpoint and quantization experiments: [xai-dissect](https://github.com/rmems/xai-dissect) and [grok-ozempic](https://github.com/rmems/grok-ozempic).
- Hardware and acceleration: [silicon-bridge](https://github.com/rmems/silicon-bridge) for checked parameter export and [myelin-accelerator](https://github.com/Limen-Neural/myelin-accelerator) for Rust/CUDA primitives.
- Upstream work: [UsagePal’s Antigravity support](https://github.com/Halloweedev/usagepal/pull/56).
- [Hugging Face portfolio](https://huggingface.co/rmems) for telemetry, trajectory, and evaluation artifacts.

</details>

## What I’m working on now

I’m reducing technical debt in the existing repos: removing unnecessary complexity, improving tests and documentation, and making experiments easier to rerun. That work is ongoing across [porukka](https://github.com/rmems/porukka), Synthetic Factory, Operation Prometheus, and Agoge Forger.

I’m also rebuilding my hands-on programming fluency alongside the math. In [Ebbifold](https://github.com/rmems/ebbifold/issues/33), I plan to work out Riemann sums by hand, write the Python implementation myself, and check that I can explain what changes when I change the sampling rule. A second planned exercise is to prototype one Spiking Adaptive Activity Quantization (SAAQ) rule in Julia, implement it in Rust, and test the two against the same fixtures.

Rust is the language I want to build in long term. I use Python for ML and Julia to try numerical ideas quickly. Agents have contributed substantially across these repos and help me move faster. I want to be able to write, debug, test, and explain more of the core work myself, then use agents to help scale it. Project-specific attribution lives in commits, pull requests, and experiment records.

I’m open to AI engineering internships, junior roles, and research collaborations.
