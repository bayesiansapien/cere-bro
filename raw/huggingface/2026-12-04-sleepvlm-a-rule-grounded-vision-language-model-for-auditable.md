---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2603.26738
url: https://huggingface.co/papers/2603.26738
arxiv_url: https://arxiv.org/abs/2603.26738
date: 2026-12-04
---

# SleepVLM: A Rule-Grounded Vision-Language Model for Auditable Sleep Staging

Sleep staging is essential for sleep assessment and disorder diagnosis. In recent years, automatic sleep staging systems have achieved accuracy approaching that of human experts, but the black-box nature of their predictions hinders clinical trust and adoption. Existing interpretability methods offer partial insight into model behavior, but their outputs still require expert reinterpretation and do not provide a direct basis for auditing individual predictions. We present SleepVLM, a vision-language model that casts sleep staging as visual reasoning over rendered polysomnography waveform images. For each epoch, SleepVLM outputs a stage together with the applicable American Academy of Sleep Medicine rules and an auditable rationale. The model is trained using a two-stage framework: waveform-perceptual pre-training followed by rule-grounded supervised fine-tuning over a mixture of fine-grained and coarse annotations. Experiments on four test sets show that SleepVLM achieves classification performance comparable to state-of-the-art methods. An automated rule audit shows that the rationales affirm the stage-defining criteria, and two trained sleep technologists gave them mostly good or excellent ratings. Attention and occlusion analyses show that the model relies mainly on the channels and epochs that the rules indicate. By coupling comparable performance with transparent, rule-grounded rationales, SleepVLM may improve the auditability of automated sleep staging in clinical workflows. To facilitate further research, we construct and release MASS-EX, an expert-annotated dataset for rule-grounded sleep staging with rule annotations and, for a subset of epochs, rationales. The code, model weights, and dataset are publicly available at https://github.com/Deng-GuiFeng/SleepVLM.
