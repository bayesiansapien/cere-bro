---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.21694
url: https://huggingface.co/papers/2612.21694
arxiv_url: https://arxiv.org/abs/2612.21694
date: 2026-12-18
---

# UE-Edit: Engine-Rendered High-Consistency Pairs for Instruction-Based Video Editing

Training-based instruction-guided video editing relies on paired supervision to learn the desired transformations while preserving unrelated content. However, existing data construction pipelines based on generative models may introduce unintended changes and limit the range of supported editing operations. To address these limitations, we introduce UE-Edit, a controllable data construction pipeline based on Unreal Engine. By explicitly modifying only the attributes targeted by each instruction while keeping other configurations unchanged, UE-Edit produces editing pairs with accurate visual correspondence and consistent non-target content. Its automated pipeline further enables scalable construction of UE-Edit-410K, comprising 410,445 triplets of source, instructions, and target videos across 41 UE scenes and 42 fine-grained editing types. Compared with VACE-1.3B, a representative generative model to construct paired data, UE-Edit achieves a 44.8* speedup while consuming less peak GPU memory. To bridge the appearance gap between rendered scenes and real-world videos, we propose Scene-Editing Decoupled Adaptation, which separates scene appearance modeling from shared editing capability learning. Extensive experiments demonstrate the effectiveness of our dataset and method in diverse editing tasks and their generalization to real-world videos.
