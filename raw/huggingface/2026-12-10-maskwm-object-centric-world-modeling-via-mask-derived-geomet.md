---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.07627
url: https://huggingface.co/papers/2612.07627
arxiv_url: https://arxiv.org/abs/2612.07627
date: 2026-12-10
---

# MaskWM: Object-Centric World Modeling via Mask-Derived Geometry

A key question in visual world modeling is how to represent objects to predict their motion and interactions. Many object-centric world models encode geometry implicitly in learned slots or estimate explicit geometric attributes with learned encoders. We introduce MaskWM, an object-centric world model that constructs one state for each tracked object from the masks of a frozen segmentation model. Each state combines explicit 5D geometry computed from the moments of the object's mask, capturing center, size, orientation, and elongation, with appearance features pooled within the same mask from a frozen visual encoder. A causal tracker maintains object correspondence across frames, and a Transformer-based dynamics predictor, trained without image reconstruction, autoregressively forecasts per-step changes in geometry and appearance. Compared with the evaluated object-centric world models, MaskWM reduces object-center trajectory error on synthetic and real-world videos, improves foreground mask overlap in future frames, and achieves higher accuracy on predictive questions in physical reasoning benchmarks. Ablations show that mask-derived geometry substantially reduces trajectory error and complements appearance features in physical reasoning.
