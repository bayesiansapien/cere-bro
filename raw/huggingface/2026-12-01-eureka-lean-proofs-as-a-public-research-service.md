---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.657122+00:00
arxiv_id: 2611.41292
url: https://huggingface.co/papers/2611.41292
arxiv_url: https://arxiv.org/abs/2611.41292
date: 2026-12-01
---

# Eureka: Lean Proofs as a Public Research Service

Eureka is a public service that completes proofs in Lean. It runs an open-weight model, DeepSeek-V4.1-Flash, with no task-specific training, on research computing at the Texas Advanced Computing Center (TACC). A proof is returned after an independent checker confirms that the user's statements are unchanged and replays the proof in Lean's kernel. Across eight benchmarks in competition mathematics, graduate stochastic processes and program verification, Eureka proves 1,896 of 2,012 entries (94.2%; the 12 Putnam 2025 problems also appear in PutnamBench). On PutnamBench it proves 670 of 672 problems for 0.17 per problem, counting failed attempts and pricing tokens at DeepSeek's off-peak list rates. This ties the lowest cost reported at this level of coverage; the other systems that reach it report 3.52 to $74 per problem. Eureka also proves all 12 Putnam 2025 problems, all 77 AlgoVeri tasks (writing each program as well as its proof), 188 of 189 VERINA tasks and 585 of 600 NTP4VC verification conditions, and refutes the remaining VERINA task and nine of the NTP4VC conditions. In the recorded runs, the model does most of its reasoning in the first third of a search and then tests candidate steps in Lean; model generation takes 86% of single-agent run time, and cached context accounts for 97% of tokens and 20% of cost. The harness and Lean tooling are open source, and all recorded runs are released.
