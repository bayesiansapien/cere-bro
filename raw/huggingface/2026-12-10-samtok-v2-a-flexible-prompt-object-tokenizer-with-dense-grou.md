---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14240
url: https://huggingface.co/papers/2612.14240
arxiv_url: https://arxiv.org/abs/2612.14240
date: 2026-12-10
---

# SAMTok-v2: A Flexible-Prompt Object Tokenizer with Dense Grounded Data at Scale

Pixel-level abilities let a multimodal large language model (MLLM) perceive and refer to image regions. SAMTok shows that two discrete tokens can represent an object, enabling an unchanged MLLM to learn region understanding and mask generation through next-token prediction. However, its tokenizer requires mask inputs, its training data provide limited dense grounded descriptions, and balancing region understanding with mask generation remains challenging. We present SAMTok-v2 with four significant improvements: (1) A flexible-prompt object tokenizer maps point, box, and mask prompts to a shared two-token representation. (2) DenseWorld-v2 annotates 11.2M SA-1B images with object masks and dense captions linked through phrase-to-object associations. We use these interleaved text and object tokens for mid-training with general VQA replay. (3) Post-training constructs experts for segmentation, region captioning, dense grounded captioning, and VQA. Cold-start SFT on expert-generated responses and multi-teacher on-policy distillation (MOPD) integrate their capabilities, with balanced loss contributions across expert routes. (4) Re-Refer repairs referring expressions for segmentation evaluation, giving the Re-RES benchmark, while a DGC benchmark separately measures caption content and phrase-to-mask grounding. SAMTok-v2 4B achieves 79.5 gIoU on GRES, 65.5 grounded recall on DGC, and 68.6 on REGC. Its average across six VQA benchmarks is 79.1, 0.5 points below its backbone. We also provide various model sizes from 0.8B to 27B.
