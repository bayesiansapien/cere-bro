# Two benchmarks of real agent work, both in HuggingFace and DAIR

**Date:** 2026-12-08
**Links:** [ORGWorld](https://arxiv.org/abs/2612.04464) · [ProgramGen](https://arxiv.org/abs/2612.03336)

## TL;DR

In a simulated nine-hour office day, 13 of 18 frontier models finish fewer than one day in five. ORGWorld tests agents as coworkers. ProgramGen builds training environments for coding agents from real repositories. Short tasks hide whether an agent can juggle duties for hours, and good long-horizon training data is scarce.

**What's the core novelty?**
ORGWorld counts a day as solved only if every duty is done and nothing forbidden happens. ProgramGen regenerates only the parts of a task that fail validation, which holds down cost.

**Key takeaways**
- ORGWorld: Claude Fable 5.2 solves 69.6% of 56 workdays and Gemini 4 Carbon 55.4%.
- ProgramGen: 2,585 trajectories lift Qwen3.8-27B from 41.6% to 60.2% on DeepSWE.

**Gaps in the study**
Colleagues in ORGWorld are simulated. ProgramGen's gains are on one student model.

**Industrial implication**
Unsupervised all-day agents are not ready for most models. Targeted training data still moves a small open model a long way.

## Relation to prior wiki

- Concept pages: [agent benchmarks](agent-benchmarks.md), [agent training environments](agent-training-environments.md).

## Raw source

- [2026-12-07-orgworld-benchmarking-ai-agents-as-collaborative-coworkers-i.md](../../raw/huggingface/2026-12-07-orgworld-benchmarking-ai-agents-as-collaborative-coworkers-i.md)
- [2026-12-07-programgen-scalable-environment-construction-for-long-horizo.md](../../raw/huggingface/2026-12-07-programgen-scalable-environment-construction-for-long-horizo.md)
- [2026-12-08-000348-dair-academy.md](../../raw/dair/2026-12-08-000348-dair-academy.md)
