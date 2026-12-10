---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.12957
url: https://huggingface.co/papers/2612.12957
arxiv_url: https://arxiv.org/abs/2612.12957
date: 2026-12-09
---

# Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving

Quantization reduces the memory, bandwidth, and compute requirements of LLM inference, but its end-to-end benefits are highly deployment-dependent. Typically, human experts propose a single quantization method and attempt to demonstrate its superiority across all model-hardware combinations, overlooking opportunities for deployment-specific optimization. To this end, we introduce QScientist, the first fully automated agentic framework that discovers novel quantization schemes specialized to the deployment at hand and co-designs quantization with its underlying GPU kernels to fully leverage native hardware primitives. Without human intervention, QScientist surpasses the Pareto frontier of SoTA quantization methods on different downstream benchmarks, and consistently discovers genuinely novel quantization strategies across diverse GPU-model pairs. For instance, in a 4-hour exploration, QScientist discovers quantization schemes that, at matching downstream accuracy, outperform SoTA MACaQ by 1.26times on the RTX PRO 6000 and NVIDIA's NVFP4 by 1.23times on the H200 served with vLLM. QScientist enables practitioners to automatically obtain deployment-specific quantization schemes, without having to rely on generic solutions or costly manual co-design. More broadly, our results highlight the potential of autonomous agents to optimize critical infrastructure components, such as LLM serving quantization, showcasing the full RSI (Recursive Self-Intelligence) potential of these agents.
