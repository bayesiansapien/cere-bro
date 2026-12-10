---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.11698
url: https://huggingface.co/papers/2612.11698
arxiv_url: https://arxiv.org/abs/2612.11698
date: 2026-12-09
---

# Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps

Image and video editors regenerate every token, even for a local edit, so unedited content drifts and every edit pays the cost of a whole new image. We find that a local edit lives in a few latent tokens: pasting only these tokens into the input latent preserves the edit and leaves everything else intact. Inspired by this, we present Revelio, which edits only the tokens that should change. A map predictor, repurposed from the editing diffusion transformer, predicts a sparse edit map in a single forward step, and a sparse editor, fine-tuned from the same model, denoises only the marked tokens and copies the rest from the input. Unedited tokens are thus kept exactly, and compute follows the edit. Experiments on few-step and many-step image editors and a video editor show high-quality edits with 2.8 to 3.9times less diffusion transformer compute, more than prior region-skipping methods and superior content preservation. The method further enables map-guided editing and drift-free multi-turn editing.
