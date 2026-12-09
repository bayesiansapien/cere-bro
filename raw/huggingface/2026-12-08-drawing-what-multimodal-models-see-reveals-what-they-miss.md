---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.09390
url: https://huggingface.co/papers/2612.09390
arxiv_url: https://arxiv.org/abs/2612.09390
date: 2026-12-08
---

# Drawing What Multimodal Models See Reveals What They Miss

What does a multimodal model miss when it looks at an image? We introduce Visual Self-Interpretation, which uses a unified multimodal model's image generation capabilities to visualize its internal representations. We find that a model is more accurate when its self-interpretations faithfully depict question-relevant details in the input. Capitalizing on this, we exploit discrepancies between original images and their visual self-interpretations to generate questions that models frequently miss. Our method discovers 2.2-4.1times more failures than directly generating questions from original images alone, with over 97% of them novel compared to the baseline. Beyond discovery, these visualizations help explain why a model fails by exposing its visual confusions. Using the discovered questions, we construct the Multimodal Blind Spots (MMBS) benchmark, which uncovers failures even in stronger models such as GPT-6-Astra. Our results suggest that asking a model to draw what it sees can reveal what it misses.
