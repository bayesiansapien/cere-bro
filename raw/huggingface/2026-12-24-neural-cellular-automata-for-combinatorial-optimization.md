---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.37874
url: https://huggingface.co/papers/2612.37874
arxiv_url: https://arxiv.org/abs/2612.37874
date: 2026-12-24
---

# Neural Cellular Automata for Combinatorial Optimization

Popular heuristics for solving combinatorial optimization problems on graphs, such as greedy descent, simulated annealing, and Langevin-based samplers, often rely on local search and sampling methods. These methods use hand-designed rules to explore the space of feasible solutions. In contrast, neural solvers learn a distribution over the space of feasible solutions, with the goal of assigning more mass to low-energy samples. However, they do not consistently outperform strong sampling methods and can show a significant decrease in performance on unfamiliar graph families. In this work, we investigate whether a learned neural local rule can compete with both traditional heuristics and neural solvers while also transferring to unseen graph families. We introduce Neural Cellular Automata for Combinatorial Optimization (NCA-CO), in which each variable updates its state based on its neighbors' states using a small neural network shared across the graph. To train this neural rule without labels, we optimize the expected objective value at the end of a multi-step rollout, allowing worsening moves that contribute to a lower final energy. Across seven benchmarks, NCA-CO achieves the best or joint-best result in 20 of 21 time-matched comparisons with the baselines. The learned rule also transfers better to unseen graph families than other neural solvers. Code and pretrained models: https://github.com/Idriss-Malek/NCACO
