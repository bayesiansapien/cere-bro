---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.02821
url: https://huggingface.co/papers/2612.02821
arxiv_url: https://arxiv.org/abs/2612.02821
date: 2026-12-04
---

# DR Tulu 2: Scaling Simulated Environments for Deep Research Agents

Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environment construction for coding agents, we introduce DR-Anything, a framework that co-designs research tasks and simulated search environments for long-horizon RL. Given a document collection and a small set of seeds, DR-Anything uses a Deep Research agent to synthesize questions and verifiers grounded in the collection, and expands the local search corpus with web pages an agent is likely to issue queries for. We use DR-Anything to construct training environments for general web search, finance, and science. Local retrieval reduces search wait time per rollout 233-fold, enabling substantially higher training throughput without per-query API fees. We observe no sim-to-real gap across the three domains, with agents trained in simulation matching the performance of those trained using live search. Trained entirely in these simulated environments, our model, DR-Tulu2-4B, sets a new state of the art among open Deep Research agents on 9 of 10 diverse benchmarks, outperforming specialized agents nearly 10 times its size and on par with general models nearly 100 times its size.
