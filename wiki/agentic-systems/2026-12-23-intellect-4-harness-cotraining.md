# INTELLECT-4 and INTELLECT-5-mini: train the model in its harness, let agents run the cluster

**TL;DR.** Prime Intellect post-trained a 284B open model inside its own agent harness (the code that runs tools and manages context). With weights fixed, that harness scores higher and costs about a third as much as Claude Code. A second report covers a from-scratch 87B model built by three people with agents writing most kernels.

## INTELLECT-4 (2612.35428)
- 284B MoE (13B active) from DeepSeek-V4-Flash-Base. 1,130 reinforcement learning steps in 9.5 days on 456 B200s.
- Beats DeepSeek-V4-Flash-0731, post-trained from the same base, on 13 of 14 suites.

| Harness, same weights | Pass rate | Cost per episode |
|---|---|---|
| Prime Agent (native) | 71.6% | $0.067 |
| Claude Code | 66.7% | $0.192 |
| Pi | 63.0% | $0.054 |

- This is a Terminal-Bench subset. The model learned in Prime Agent, so the result shows the value of co-training, not that one harness is best for every model.

## INTELLECT-5-mini
- 87B total, 3.6B active, 5.5T tokens, 5.5 days on 1,024 H100s, a three-person team.
- Agents wrote most custom kernels. 91.6% goodput (useful training time) with no human intervention on infrastructure.
- Efficiency comparisons with other labs rest on Prime Intellect's own compute estimates.

## Relation to prior wiki
Concept page: [agent harness engineering](agent-harness-engineering.md). Kernel work pairs with [RSI-Kernel](../hardware/2026-12-23-rsi-kernel.md).

## Source
[INTELLECT-4 paper](https://arxiv.org/abs/2612.35428) · [INTELLECT-5-mini report](https://www.primeintellect.ai/pretraining)
