---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.21677
url: https://huggingface.co/papers/2612.21677
arxiv_url: https://arxiv.org/abs/2612.21677
date: 2026-12-18
---

# ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models

Inspired by the success of vision-language models (VLMs), vision-language-action models (VLAs) have been proposed to extend pretrained VLMs to embodied decision-making with action prediction heads by training on robot data. However, generalization remains a key challenge for VLAs, particularly under out-of-domain distribution shifts. Existing methods mainly exploit the inherited visual-language understanding ability of VLMs for object- or semantic-level generalization, but often struggle with action-related generalization, such as variations in robot initial states and camera views. We attribute this limitation to the representation gap between VLM pretraining and VLA requirements: VLMs learn object- and semantic-centric representations, while VLA tasks require action-aware representations that capture discriminative action-related information. To bridge this gap, we propose ActAlign, a method for learning action-aware representations without additional annotations. First, ActAlign leverages action embeddings as dense supervision to explicitly align VLM representations with action-aware structures through a decoder-based reconstruction objective. Second, it shares the action decoder between the alignment module and the diffusion action head, combining representation alignment and action generation within a unified action-aware latent space for better generation. Extensive experiments on simulation and real-robot benchmarks show that ActAlign improves VLA performance and generalization.
