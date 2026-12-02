---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.654272+00:00
arxiv_id: 2611.35456
url: https://huggingface.co/papers/2611.35456
arxiv_url: https://arxiv.org/abs/2611.35456
date: 2026-12-01
---

# Memryoshka: Adaptive-Fidelity Video Memory for Streaming VLMs

Existing streaming VLM memory systems manage limited storage by selecting, merging, or discarding visual evidence, often retaining representations at fixed precision. We observe that visual tokens are highly compressible along their feature dimension with little loss in downstream accuracy. This reveals a key trade-off: under a fixed memory budget, preserving broader temporal coverage at lower fidelity may be preferable to retaining fewer observations at high precision. We introduce Memryoshka, a training-free adaptive-fidelity memory that jointly allocates storage across frames, tokens, and precision. Visual tokens are stored as nested bitstreams, where longer prefixes recover increasingly finer detail. A shared price per bit determines which evidence to retain and at what precision, allowing stored codes to be progressively shortened without revisiting past frames. Across long-video and streaming benchmarks, Memryoshka matches the average accuracy of an uncapped full-precision memory under the same prefill context budget, using just 7.2 MB of storage, roughly 1,000 times less than storing one hour of full-precision visual tokens. It substantially improves performance over existing visual-memory baselines. These results highlight the importance of jointly adapting temporal coverage and representation fidelity for efficient long-term visual memory.
