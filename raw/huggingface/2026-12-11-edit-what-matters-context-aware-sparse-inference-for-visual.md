---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.16694
url: https://huggingface.co/papers/2612.16694
arxiv_url: https://arxiv.org/abs/2612.16694
date: 2026-12-11
---

# Edit What Matters: Context-Aware Sparse Inference for Visual Editing

Pretrained image editors process every image token at every denoising step. As a result, a local edit costs as much as a full redraw. We present SLICE (Sparse Localized Inference for Context-Aware Editing), which runs the editor only on the tokens selected for an edit and their context, without retraining the editor or changing the number of steps. A single edit evaluation selects these tokens by comparing the predicted velocity with the velocity that would exactly reconstruct the source image, then discounting differences that would occur without an edit or are not spatially consistent. Since running the editor only on these tokens makes the predictions drift from those of the full editor, SLICE inserts occasional dense evaluations of all image tokens and treats each of them as a measurement of this drift. SLICE reuses the measured drift as a correction for the following sparse steps, and uses the same measurement with calibrated predictors to decide when to refresh the correction and how much source context to keep. On local edits, SLICE achieves 2.24times and 2.35times H100 speedups on Qwen-Image-Edit and FLUX.1 Kontext with competitive editing quality. The spatial savings of SLICE complement temporal caching, and combining the two reaches 4.37times on these edits. Since SLICE needs no retraining, sparse execution alone also applies to a four-step distilled editor and gives a further 1.66times on local edits.
