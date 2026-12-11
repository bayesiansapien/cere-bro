---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.09588
url: https://huggingface.co/papers/2612.09588
arxiv_url: https://arxiv.org/abs/2612.09588
date: 2026-12-10
---

# MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving

Sparse attention makes long-context LLM inference tractable, yet multi-turn agent workflows still accumulate massive KV histories across tool calls and reasoning turns. With relevant blocks shifting dynamically across steps, retaining the full KV state remains essential, quickly exhausting GPU HBM and costly host DRAM. Offloading cold KV to a disaggregated SSD pool offers scalable, low-cost capacity, but incurs long cross-node read latency. As existing sparse-attention offloading systems treat the model as a black box, they lose the opportunity to hide this latency behind inference computation.
  We present MFlashKV, a model-storage co-design for serving sparse attention from an HBM-SSD hierarchy, saving the cost of additional host DRAM. Its key insight is to make KV selection timing a model design choice. Specifically, a trained 2-layer lookahead produces the actual selections that attention consumes, eliminating prediction-induced corrections and creating separate windows for selection and fetching. Learned index compression and a shared, page-aligned KV representation reduce the work within these windows: the index stays in HBM, and each missing KV block requires one 4 KiB SSD read. To bound misses per window, a cache planner shares one exact-LRU HBM pool per GPU across layers and requests and warms it from prefill selections. A GPU-driven transport then batches asynchronous accesses for the remaining misses to local and remote SSDs without per-I/O CPU work at either endpoint. We apply MFlashKV to the 3T-parameter-class production model MiniMax-M4. MFlashKV preserves model accuracy and achieves HBM-level throughput while storing KV on SSDs. Compared with Janus, the state-of-the-art speculative prefetching system, MFlashKV delivers 1.5--1.8times the output throughput and reduces latency per output token by 48-52%.
