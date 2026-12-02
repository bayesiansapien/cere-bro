---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.659255+00:00
arxiv_id: 2611.41675
url: https://huggingface.co/papers/2611.41675
arxiv_url: https://arxiv.org/abs/2611.41675
date: 2026-12-01
---

# HumanDec: Are System One Decision Models Better Predictors of Human Visual Choices?

Adapting pretrained visual models to human behavior requires choosing an initialization and supervision that capture systematic errors. We ask whether System One decision models offer a transferable advantage over their base counterparts. Using two matched model pairs, we assess (1) starting performance, (2) the effect of human-choice training and (3) transfer from model-vs-human to ImageNet16H. With source-validation temperature calibration, decision checkpoints start ahead in human-choice negative log-likelihood (NLL) in six external settings. Human-choice adaptation reduces or reverses this advantage in 16 of 18 paired contrasts, with one opposite and one uncertain shift. Human supervision supplies image-specific information beyond the tested class-average, teacher and shuffled targets. On source-nonoverlapping ImageNet16H, 29 of 36 paired 95% intervals for overall NLL favor correct-label training, and seven contain zero. On trials where observers err, human-choice training matches their specific wrong choice 2.2 to 2.7 percentage points more often across the three source holdouts. These findings motivate evaluating transfer after fine-tuning to guide checkpoint choice and measuring agreement on specific errors alongside overall choice likelihood to assess human supervision.
