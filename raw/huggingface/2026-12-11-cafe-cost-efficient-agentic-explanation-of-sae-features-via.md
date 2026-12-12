---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.17119
url: https://huggingface.co/papers/2612.17119
arxiv_url: https://arxiv.org/abs/2612.17119
date: 2026-12-11
---

# CAFE: Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping

Sparse Autoencoders (SAEs) have improved the interpretability of large language models (LLMs) by decomposing dense representations into sparse features, but explaining these features remains a significant challenge. Recent agentic explainers tackle this problem by iterative hypothesis refinement and activation-based tests. However, refinement can continue even when additional tests yield only marginal improvements, resulting in substantial token consumption. To address this inefficiency, we propose CAFE (Cost-efficient Agentic Feature Explanation), which introduces a stagnation-aware handoff rule to terminate unproductive refinement and uses TokenChange as complementary output-side evidence for terminal verification. CAFE, this automated SAE feature explanation framework, is evaluated on SAEs from different model families with multiple runs. The extensive experiments show that CAFE can substantially reduce token consumption for iterative explanation workflows while maintaining competitive explanation quality, compared to the existing iterative agentic baselines. Further ablations show that stagnation-aware handoff reduces token consumption relative to longer fixed iteration budgets, while additional TokenChange evidence mostly benefits explanation quality. Overall, CAFE achieves a favorable trade-off between explanation quality and token consumption.
