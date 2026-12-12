---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.16893
url: https://huggingface.co/papers/2612.16893
arxiv_url: https://arxiv.org/abs/2612.16893
date: 2026-12-11
---

# C^{3}-Edit: Rethinking Complex Instruction-Guided Image Editing across Scenes, Constraints, and Compositions

Despite rapid progress in instruction-guided image editing, reliably executing complex edits remains challenging. Existing benchmarks offer only a fragmented view of editing complexity, failing to systematically characterize the factors governing real-world difficulty. To bridge this gap, we present C^{3}-Edit Bench, grounded in three complementary dimensions: sCene complexity, fine-grained Constraints, and operation Compositions. It comprises 1,300 carefully curated tasks across four difficulty tiers and combines atomic checklist verification for instruction following with region-decoupled visual consistency assessment for target attribute preservation and non-target consistency. Extensive evaluations of existing editing approaches reveal their persistent limitations in complete instruction execution and uninstructed content preservation; even the top-performing model, GPT Image 2, fully satisfies only 41.38% of Extreme tasks. To address these limitations, we propose C^{3}-Edit Agent, a training-free framework integrating multi-strategy exploration, verifiable progressive refinement, and source-pixel anchoring. Across all 21 evaluated approaches, our agent achieves competitive overall strict instruction accuracy and the highest non-target consistency (31.50 dB PSNR, 0.9046 SSIM). Together, our benchmark and agent establish a solid foundation for more comprehensive evaluation and reliable execution of complex image editing.
