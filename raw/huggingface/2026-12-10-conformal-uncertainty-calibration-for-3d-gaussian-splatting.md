---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.15426
url: https://huggingface.co/papers/2612.15426
arxiv_url: https://arxiv.org/abs/2612.15426
date: 2026-12-10
---

# Conformal Uncertainty Calibration for 3D Gaussian Splatting

3D reconstruction from images is a fundamentally ambiguous task. Ground-truth 3D representations are rarely available, and reconstructions are vulnerable to errors and uncertainties arising from multiple sources, including sparse views, occlusions, and optimization effects. Existing uncertainty methods provide a variety of scores, but are often designed around particular sources of error or downstream applications. We instead propose conformal prediction as a flexible and unifying approach for calibrating such scores in the predictive image space, where ground-truth views are available. Our approach accommodates a wide range of uncertainty scores and yields pixel-wise prediction sets for novel views with finite-sample, distribution-free coverage guarantees. Applied to 3D Gaussian Splatting, we demonstrate its use through calibrated uncertainty maps and downstream tasks such as active view selection, free-space assertion, and risk-controlled pruning. Overall, our results position conformal prediction as a convenient framework for uncertainty-aware decision-making in 3D reconstruction.
