---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.46915
url: https://huggingface.co/papers/2612.46915
arxiv_url: https://arxiv.org/abs/2612.46915
date: 2026-12-30
---

# Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input

Reasoning models spend substantial compute on long chains of thought yet freeze their input key-value cache after prefill, reading the prompt only once. Across four reasoning models, adding candidate facts cuts multi-hop accuracy by 10.4-24.0 percentage points. Controls matching length and target position recover 9.4-15.9 points of pooled accuracy, showing the drop comes from candidate count rather than length. Attention attribution and a Gaussian scaling law trace this decay to cumulative background dilution from many ordinary distractors outweighing the worst rival; once a distractor leads, uniform sharpening provably fails. Refreshing all-layer keys and values on just the 0.23% of rows mentioned mid-trace realigns queries and keys across layers and repairs 86.6% of misreads at zero cache growth, versus only 3.1% for in-place overwrites without suffix replay. Frozen-cache dilution and stateful refresh extend to Wikipedia prose; on non-templated MuSiQue, frozen retrieval heads route sparse paragraph repair without entity matching. A training-free online probe shows that trigger lag and replay cost cap external patching, motivating native in-loop refresh during decoding.
