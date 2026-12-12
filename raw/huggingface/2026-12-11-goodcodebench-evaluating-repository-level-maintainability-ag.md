---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.07307
url: https://huggingface.co/papers/2612.07307
arxiv_url: https://arxiv.org/abs/2612.07307
date: 2026-12-11
---

# GoodCodeBench: Evaluating Repository-Level Maintainability Agents from Real Code Reviews

LLMs increasingly write production code, yet most benchmarks only check expected test outputs. Selected on test pass rates, models grow strong at passing tests while code maintainability goes unmeasured. In real pull requests, reviewers ask authors to decouple modules, clean up APIs, simplify logic, or remove duplicate code on branches where tests already pass. We present GoodCodeBench, a benchmark of 100 code-review tasks across 91 GitHub repositories, 13 languages, and 7 offline Docker lanes spanning modularity, API design, duplication, complexity, testability, and readability. In offline containers without later Git history, agents edit code to address the review. Patches that compile and pass existing tests are graded by three LLM judges from distinct model families (given downstream callers and the human merged fix to check completeness while allowing alternative designs) and static complexity and duplication checks. Across 13 models (1,300 runs), 90.2% of patches compile and keep existing tests passing. Yet keeping tests green does not resolve the review: 51.5% of test-passing patches fail maintainability review due to partial migrations, thin wrappers, or silent bugs on untested paths. Only 43.8% of runs earn unanimous three-judge approval, led by Claude Fable 5.2 (72%) and GPT-6.1 Terra (71%), while open-weight Kimi-K3 hits 38% and models keeping tests green on over 95% of tasks score as low as 26%.
