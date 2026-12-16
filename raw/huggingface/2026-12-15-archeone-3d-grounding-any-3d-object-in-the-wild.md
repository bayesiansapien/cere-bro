---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.19038
url: https://huggingface.co/papers/2612.19038
arxiv_url: https://arxiv.org/abs/2612.19038
date: 2026-12-15
---

# ArcheOne-3D: Grounding Any 3D Object in the Wild

Multimodal large language models (MLLMs) have established a general-purpose interface for visual-language understanding, enabling strong performance across various vision tasks. However, most existing MLLMs remain fundamentally 2D-centric. These paradigms are insufficient for spatial intelligence systems that must interact with the physical world, where instructions should relate to objects in 3D. We present ArcheOne-3D, a 3D-native MLLM that extends the MLLM paradigm from 2D image-language understanding to instruction-guided 3D object grounding. Given an image and a natural-language instruction, ArcheOne-3D identifies the objects referred to by the instruction and directly outputs structured 3D bounding boxes. Moreover, it can interpret depth input to further enhance spatial perception. To support this capability, we introduce four natural language instruction-based 3D grounding tasks alongside conventional tasks using labels and 2D prompts, covering semantic reasoning and spatial understanding. We build a large-scale dataset spanning these tasks, containing 858K images and depth maps, 4.69M 3D boxes, and 8.50M instruction-response pairs, with an average of 5.47 boxes per image. Extensive experiments across seven instruction types and four grounding benchmarks show that ArcheOne-3D outperforms specialist monocular 3D grounding models and spatial understanding models, demonstrating strong instruction understanding and spatial localization capabilities. Notably, VLA models built on ArcheOne-3D improve the success rate on RoboTwin2.0 by 4.2%, highlighting its potential for downstream task transformation. The code is available at https://github.com/ArcheOne-AI/ArcheOne-3D.
