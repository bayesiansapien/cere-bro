---
title: "Agent teams: Mighty Models Terrible Teammates, Agent Management Science, EnvOpt, Endogenous Forgetting, MobileLLM-R2"
date: 2026-12-03
source: https://arxiv.org/abs/2612.01514
raw: ../../raw/huggingface/2026-12-02-mighty-models-terrible-teammates.md
tags: [multi-agent, communication, training-environments, rl, on-device]
---

# Agents as teammates, and the training data that shapes them

**TL;DR.**
- **Mighty Models, Terrible Teammates (2612.01514).** Seven frontier models paired on four collaborative engineering tasks with private constraints (702 live episodes, 4,042 pairwise preferences, 2,560 mid-task handoffs). Task scores, post-task ratings and retention checks stay near 100%, but **peer preference drops sharply and mid-task takeovers collapse when the upstream model omits its private rules** (inside GPT-6.2 Astra's own runs: 100.0% to 45.6%, p = 0.0005). Transcript crossovers show partners react to omitted task-critical rules (+24.6 points), not tone (0/96 flips) or recap length. Under-informing and verbosity are contagious; concise, proactive teammates let cheap worker models match frontier takeover reliability while cutting partner compute.
- **Agent Management Science (Northeastern + Stanford, via social).** The same GPT-6.1 Sol agents went from 35% to 78% on the hardest ArXivMath problems purely by changing how they were organized; @omarsar0 frames agent management as a scaling axis.
- **EnvOpt (2611.41901, HF #3).** Data-centric RSI for tool agents, where the data is executable environments. A capable agent asked to build training environments loses the thread from observed failure to environment to learning outcome. EnvOpt keeps a traceable behavioural map, builds environments against explicit training targets, and refines with accumulated feedback. Consistent gains on τ²-Bench, BFCL-v4 and AppWorld where a vanilla agent baseline shows no trend.
- **Endogenous Forgetting in RL Post-Training (2611.35529).** Because the model chooses its own training data in on-policy RL, it forgets behaviours it used to reach. Supervised training on an RL run's successful traces *in time order* forgets more than training on them shuffled; replaying past successful trajectories reduces forgetting and oscillation and improves solution coverage at equal or better pass@1.
- **MobileLLM-R2 (2611.39870, Meta).** End-to-end recipe for small on-device agentic models: agentic ability is set mostly in pre-training and mid-training; post-training sharpens but does not recover missing capability. Data mixtures are tuned by influence-based selection; "sampling lift" predicts post-training headroom. 1.2T pre-training tokens.

## Relation to prior wiki pages
- **Mighty Models complements parallel agent teams** (11-11, ten teams of ten beat 100 independent agents on 10 of 12 tasks, [summary](2026-11-11-agent-cost-harness-agency-waste-infrathon.md)): that paper found team size matters; this one finds the communication protocol inside the team is where frontier models fail. Both point at organization, not model size, as the lever, which Agent Management Science now quantifies.
- **Cost angle:** concise teammates are a token optimization, the multi-agent counterpart of the harness token-bill thread on [agent-harness-engineering](agent-harness-engineering.md). Yesterday's MACA (token-penalized orchestration, +8.42% with 43% fewer tokens) is the trained version.
- **EnvOpt and Arga Labs' Pantheon launch** (self-improving environments as a product, YC) extend [agent-training-environments](agent-training-environments.md): static RL environments go stale as the agent improves.
- **Endogenous forgetting** gives a mechanism for the RL-coverage complaints on [rl-for-llms](../llms-foundation-models/rl-for-llms.md): replay is a cheap, old fix that on-policy RLVR pipelines dropped.
- Concept page: [multi-agent-systems](multi-agent-systems.md).

Sources: [2612.01514](https://arxiv.org/abs/2612.01514) · [EnvOpt](https://arxiv.org/abs/2611.41901) · [2611.35529](https://arxiv.org/abs/2611.35529) · [MobileLLM-R2](https://arxiv.org/abs/2611.39870) · [Agent Management thread](https://x.com/TheTuringPost/status/2128281952721555593) · raw: [Mighty](../../raw/huggingface/2026-12-02-mighty-models-terrible-teammates.md), [EnvOpt](../../raw/huggingface/2026-12-02-envopt-closed-loop-environment-optimization-for-agent-post-t.md), [Forgetting](../../raw/huggingface/2026-12-02-endogenous-forgetting-in-rl-post-training.md)
