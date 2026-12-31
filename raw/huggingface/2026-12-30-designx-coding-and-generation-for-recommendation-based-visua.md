---
source: farmer/huggingface
farmed: 2026-12-31T10:38:00+05:30
arxiv_id: 2612.43775
url: https://huggingface.co/papers/2612.43775
arxiv_url: https://arxiv.org/abs/2612.43775
date: 2026-12-30
---

# DesignX: Coding and Generation for Recommendation-Based Visual Design

Despite recent advances in AI visual generation, professional design still faces two challenges: enabling non-experts to create professional-quality designs and converting raster images into unified, editable representations of raster images, vector graphics, and text. To address these challenges, we present DesignX, a recommendation-based visual design agent that enables both professional design creation and raster image decomposition. For the visual design agent, we construct a large-scale template library covering diverse visual design categories and develop three specialized skills: a cataloging skill for organizing and continuously expanding the template library, a coarse-to-fine retrieval skill for efficiently identifying relevant templates, and a generation skill that adapts templates according to user requirements. We also introduce a preference memory that makes recommendations more personalized with each interaction. Beyond raster-only generation, we introduce a raster image decomposition framework consisting of a vision-language model (VLM), an RGBA-based diffusion transformer (DiT), and a text-attribute predictor. Specifically, we design a structured decomposition protocol that enables the VLM to parse visual design into six editable elements with positions and descriptions while directly generating code for simple vector primitives. The RGBA-based DiT extracts individual layers from VLM descriptions and completes occluded regions, while the text-attribute predictor jointly predicts typography attributes through a multi-head Transformer architecture. Furthermore, we introduce synthetic collage data augmentation to improve model robustness. Finally, we establish a comprehensive visual design benchmark spanning diverse categories to facilitate future research.
