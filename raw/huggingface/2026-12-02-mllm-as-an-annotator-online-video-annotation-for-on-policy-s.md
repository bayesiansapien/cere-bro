---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.40814
url: https://huggingface.co/papers/2611.40814
arxiv_url: https://arxiv.org/abs/2611.40814
date: 2026-12-02
---

# MLLM-as-an-Annotator: Online Video Annotation for On-Policy Self Distillation

On-policy self-distillation (OPSD) post-trains a model with token-level supervision from the model itself. However, the model serves as the teacher only when given privileged information from human-annotations. These annotations are costly for video and are fixed before training, so the student continues to train on questions that are already answered correctly. We propose MLLM-as-an-Annotator, an online data generation loop in which a multimodal large language model (MLLM) annotates raw videos at every training step. The MLLM annotator generates questions, pseudo-answers, and privileged information, which replace the human annotations that OPSD requires. The student and the MLLM annotator form a closed loop: the student is trained on the generated annotations, and the MLLM annotator is trained on feedback from the current student. Without any human annotation, our method improves Qwen3-VL-4B by 3.7 points on average across 10 video benchmarks, achieves the best results on all of them. Our method also outperforms OPSD trained on human annotations. These results suggest that the annotations for video post-training can be learned during training rather than collected in advance.
