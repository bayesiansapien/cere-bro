---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.21727
url: https://huggingface.co/papers/2612.21727
arxiv_url: https://arxiv.org/abs/2612.21727
date: 2026-12-15
---

# Dual Stream Visual Perception for High-Frame-Rate Video Understanding

Mainstream Video Large Language Models (Video-LLMs) rely on a single static image-semantic visual encoder paired with sparse frame sampling. While effective for general scene comprehension, this single-stream paradigm fundamentally struggles with high-frame-rate video understanding: static semantic encoders lack native temporal modeling and remain insensitive to rapid, fine-grained variations even with denser sampling, whereas native video encoders capture continuous dynamics but lack high-level semantic representations. In contrast, the human visual system naturally resolves this tension through two complementary pathways: the ventral pathway for semantic recognition and the dorsal pathway for motion and action perception. Inspired by this biological mechanism, we propose Dual Stream Visual Perception for Video-LLMs, which complements the low-frame-rate semantic ventral stream with a high-frame-rate dorsal stream that captures fine-grained motion and lip dynamics, interleaving both streams along the temporal axis. Extensive experiments demonstrate that our framework achieves mutual reinforcement across general video comprehension, fine-grained action recognition, and lip reading, while exhibiting functional specialization and cooperative behaviors that closely mirror the human visual system.
