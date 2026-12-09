---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.11715
url: https://huggingface.co/papers/2612.11715
arxiv_url: https://arxiv.org/abs/2612.11715
date: 2026-12-08
---

# LoopViM: Looped Visual Memory Transformer

Looped transformers reuse parameters for iterative reasoning, but full attention incurs costs linear in recurrent depth and quadratic in input token count. We introduce LoopViM, a looped visual memory transformer that supports recurrent visual reasoning through a compact working memory while retaining dense features for fine-grained prediction. Initialized from sampled input features, the memory persists across recurrent iterations and is updated jointly with the dense features. At each iteration, it gathers evidence from the dense context and redistributes the resulting information to guide subsequent feature updates. Training a single model across memory capacities and recurrent depths enables both quantities to be adjusted at inference time. Experiments on multi-view 3D reconstruction show comparable quality to the full-attention recurrent baseline (DVLT) with 4.7x less computation, or a 37.8% higher mean task score at comparable compute. Runtime profiling at 1,000 views across five presets shows approximately 3x-12x speedups. These results position compact working memory as a practical interface for efficient iterative spatial reasoning.
