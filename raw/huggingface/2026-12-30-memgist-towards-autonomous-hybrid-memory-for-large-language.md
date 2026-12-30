---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.45943
url: https://huggingface.co/papers/2612.45943
arxiv_url: https://arxiv.org/abs/2612.45943
date: 2026-12-30
---

# MemGist: Towards Autonomous Hybrid Memory for Large Language Models

The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabling efficient and end-to-end trainable memory management. However, existing native memory architectures often suffer from information loss due to latent compression and limited adaptability due to predefined memory management strategies. To address these challenges, we propose MemGist, a native memory architecture featuring hybrid memory representations and autonomous memory management. MemGist encodes historical information into contextualized hidden states of selected memory tokens that serve both as compact working representations and as native indices for retrieving paired verbatim text, balancing efficiency and information fidelity. Through dedicated memory tokens, MemGist autonomously determines what to retain, when to recall latent memories, and when to retrieve verbatim details, enabling adaptive memory management across diverse scenarios. Through three stages of supervised fine-tuning, MemGist progressively learns to encode and utilize latent memories, autonomously manage memory storage and recall, and retrieve verbatim details when needed. We then employ reinforcement learning to further explore and refine memory management strategies. Across diverse benchmarks, MemGist outperforms other native memory architectures. With a 128K-token history, MemGist achieves a 3.66times decoding speedup over the full KV cache baseline. Further analysis also shows that MemGist exhibits strong contextualized recall capabilities. These results demonstrate the effectiveness and efficiency of MemGist in long-term memory tasks.
