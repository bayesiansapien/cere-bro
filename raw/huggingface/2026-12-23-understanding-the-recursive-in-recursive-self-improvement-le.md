---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.33075
url: https://huggingface.co/papers/2612.33075
arxiv_url: https://arxiv.org/abs/2612.33075
date: 2026-12-23
---

# Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization

Coding agents plateau in local optima during kernel optimization because successive edits tune around an unchanged hardware bottleneck. Recursive self-improvement asks whether execution experience can improve not only the target kernel, but also the optimizer guiding future searches -- and help construct stronger successor optimizers. We introduce RSI-Kernel, a two-loop AI accelerator kernel optimization framework decoupling the accepted kernel, structured mechanism evidence, and conditional search policy: its inner loop runs evidence-guided refinement, while its outer loop distills reusable rules and initializes successor updates from learned parent policies. Charging policy learning upfront (approx 16M tokens), RSI-Kernel beats strong coding agents on QuantMatmul (+3.01 benchmark points over persistent Codex CLI, +4.07 over native /goal) and lifts a held-out fused add-norm-quant operator by +4.27 points over an unlearned policy. Scaling search to 500 versions on blockwise 4-bit weight matmul uncovers 15 late promotions beyond v64 (+10.19 points; 2.42-2.60times geometric-mean speedup), while explicit rules cut plateau-escape cost by 6times. In a fully measured DepthwiseConv2D run, inheriting a learned parent beats rewriting from scratch under identical feedback (+0.60 pts, 10% fewer tokens); on Kimi Delta Attention (KDA) kernels under real serving workloads, segment-parallel recurrence, block-solve decomposition, and on-chip reuse accelerate the standalone operator by 1.53times and full-model KDA core by 1.41-1.51times.
