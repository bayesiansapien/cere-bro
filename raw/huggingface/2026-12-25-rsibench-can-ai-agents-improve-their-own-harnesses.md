---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.41450
url: https://huggingface.co/papers/2612.41450
arxiv_url: https://arxiv.org/abs/2612.41450
date: 2026-12-25
---

# RSIBench: Can AI Agents Improve Their Own Harnesses?

Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this loop. But can today's agents improve their own harnesses? Do these gains generalize to unseen tasks? Which harness changes help? To answer these questions, we introduce RSIBench, a benchmark that tests whether agents can improve their own harnesses. At each round, an agent uses task trajectories to revise its open-source Pi harness, while the model weights remain fixed. If a harness revision improves performance on training tasks, it replaces the current harness. The agent then uses the revised harness to solve tasks and propose the next revision. Unlike most prior work, we evaluate the final harness on held-out tasks. We evaluate seven models on 100 tasks across Terminal, Environment Learning, Software Engineering, and Science. We define RSI lift as the final harness's held-out score minus the initial harness's held-out score. Claude Opus 5 achieves an RSI lift of +8.33 percentage points (pp) across all held-out tasks. However, for GPT-5.5, the overall gain is small (+0.55 pp) and uneven: it improves on Science training tasks but loses 8.33 pp on held-out tasks, and cross-domain transfer varies across source-target pairs, underscoring the importance of evaluating RSI on held-out tasks. Overall, RSIBench provides an empirical testbed for a concrete step toward RSI: whether a model can revise its own harness under an inherited loop and generalize those gains to unseen tasks. Code and data are available on the project page: https://rsigym.org/
