---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.31846
url: https://huggingface.co/papers/2612.31846
arxiv_url: https://arxiv.org/abs/2612.31846
date: 2026-12-22
---

# HistoDelta: Forecasting Serial Histology by Learning Only What Changes

Pathologists cut serial sections for extra stains and deeper levels, yet each costly section stays unknown until it is cut and stained. A world model that forecasts, from the current section, how the next one changes could preview it before cutting. However, registered serial sections are scarce, which limits the training of such a model. Directly training an image generator on these few pairs raises two problems: (a) Adjacent sections share most of their structure, so a forecast that predicts no change still scores high on image similarity. (b) Designed for realism, the generators we test predict changes that are too large and off the true direction. Their unscaled single samples thus lie farther from the true section in feature space than the current section does. To address these problems, we propose HistoDelta, a world model that forecasts the change between sections in frozen pathology features. To make up for the scarce pairs, HistoDelta is first pretrained on 3D prostate volumes and then fine-tuned on the target dataset. For (a), we score each forecast by how much of the error of reusing the current section it removes. For (b), HistoDelta keeps the tokens of the current section and adds a learned change to each, initialized at zero. Trained on only 1% of the skin training patients (four patients per draw), HistoDelta has the lowest average error among the forecasters we trained on the same data. On held-out prostate biopsy volumes, it also beats reusing the current section at deeper intervals of 100-300 micrometers. Our code will be made publicly available.
