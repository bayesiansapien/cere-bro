---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.127773+00:00
arxiv_id: 2611.33257
url: https://huggingface.co/papers/2611.33257
arxiv_url: https://arxiv.org/abs/2611.33257
date: 2026-12-03
---

# SWGDN: Improving Gated Delta Networks with Sliding-Window Attention

Linear attention compresses historical context into a fixed-size recurrent state, reducing the computational and memory costs of long-sequence modeling. From the perspective of test-time regression (TTR), the state matrix can be viewed as an online-learned regression model, where keys and values serve as inputs and targets respectively, and queries are used to read from the model. From this perspective, the effectiveness of state learning depends not only on the update rule but also on how the key-value learning pairs used for state updates are constructed. While existing work has largely focused on how the state is updated and organized, we investigate how the learning pairs used for state updates are constructed. To this end, we propose Sliding-Window Gated DeltaNet (SWGDN), which replaces short convolutions in Delta-Rule linear attention with sliding-window attention to perform content-dependent local aggregation of projected queries, keys, and values. Our experiments show that SWGDN makes the key-value pairs used in consecutive updates more similar than the baseline. The local mixing strategy can be incorporated into any Delta-Rule-based linear attention architecture without changing its state update equations or chunkwise parallel algorithms. We apply this strategy to two Delta-Rule variants, GDN2 and KDA, at the 340M-parameter scale. Experimental results demonstrate that SWGDN outperforms the original Delta-Rule baselines across multiple benchmarks.
