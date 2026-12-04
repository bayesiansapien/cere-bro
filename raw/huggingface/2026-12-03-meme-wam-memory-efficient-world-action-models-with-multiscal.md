---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.127625+00:00
arxiv_id: 2612.03426
url: https://huggingface.co/papers/2612.03426
arxiv_url: https://arxiv.org/abs/2612.03426
date: 2026-12-03
---

# MemE-WAM: Memory-Efficient World Action Models with Multiscale Context and Latent Transition Supervision

World action models (WAMs) have demonstrated promising capabilities in robotic manipulation, yet their limited access to historical observations hinders performance on memory-dependent tasks. Retaining extensive history incurs substantial computational costs, while aggressive compression risks discarding crucial temporal dynamics and fine-grained spatial details. To address these challenges, we propose MemE-WAM, a memory-efficient world action model that combines multiscale visual context with latent transition (LT) supervision. Our multiscale representation preserves recent observations at higher spatiotemporal resolutions while progressively compressing distant history, enabling efficient long-term context modeling. Crucially, rather than jointly generating latent actions for policy inference, we employ a training-only latent-action expert to predict past and future transitions, shaping compressed historical representations to retain task-relevant spatiotemporal information without additional inference-time computation. Extensive experiments demonstrate strong performance on RMBench (87.0%), RoboMME (69.5%), and real-world manipulation tasks. For action-chunk inference, MemE-WAM achieves a 2.8times speedup over LingBot-VA by default and a 4.0times speedup when both models use the same optimizations. These results highlight the effectiveness of LT-supervised multiscale memory for efficient long-horizon robotic manipulation.
