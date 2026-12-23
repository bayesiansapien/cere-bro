---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.34082
url: https://huggingface.co/papers/2612.34082
arxiv_url: https://arxiv.org/abs/2612.34082
date: 2026-12-22
---

# RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories

To run quantum experiments autonomously, AI agents must design circuits, adapt them to hardware constraints, and use noisy measurements to decide what to test next. Existing benchmarks rarely assess whether agents that excel at circuit design can also infer physical parameters from experimental data. We introduce RealQ-Bench, a benchmark of 20 quantum laboratory workflows spanning eight task families. The 7 simulation and 13 hardware-oriented workflows range from mapping circuits onto a grid of qubits to estimating excitation energies from spectra. Each task specifies what the agent can observe and which resources it can use. Executable verifiers check solutions against mathematical constraints and physical tolerances. We evaluate 14 model-harness configurations across 308 scored runs. The mean overall score across configurations is 0.3109. GPT-6.3 Astra with Codex leads overall (0.5869) and earns full credit on all four compilation tasks (yet ranks 13th on pulse calibration from archived scans). On the three inference tasks, even the best configuration averages only 0.2393.
