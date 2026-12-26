---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2507.14503
url: https://huggingface.co/papers/2507.14503
arxiv_url: https://arxiv.org/abs/2507.14503
date: 2026-12-25
---

# Knowledge Distillation as Conditional Generation

Knowledge distillation (KD) typically transfers knowledge by matching paired teacher and student representations or predictions, overlooking potential variations in the predictability of teacher knowledge from student representations. In this paper, we reformulate KD as a conditional generative problem and propose Conditional Generation for Knowledge Distillation (CondKD), which models the conditional distribution of teacher representations given student representations, providing a flexible framework for capturing conditional uncertainty in knowledge transfer. However, directly applying conditional generation to KD faces two challenges: the curse of high-dimensional optimization and the lack of semantic supervision from labels. To address these issues, we introduce a Split Tokenization (SplitTok) strategy, achieving stable and effective unsupervised KD. Additionally, we develop the Distribution Contraction technique to integrate label supervision into the conditional reconstruction process. Our theoretical analysis shows that Distribution Contraction provides a stable gradient surrogate for multi-task learning, enabling efficient supervised training without explicit classification loss on multi-step sampling image representations. With such a simplified and unified objective, our training eliminates heavy hyperparameter tuning and effectively scales to strong training schedules. Experiments demonstrate that CondKD improves over the KL baseline by 16.29\% under unsupervised KD on CC3M. With label supervision, our method achieves 82.36\% top-1 accuracy with ResNet-50 on ImageNet in 600 epochs without extra data, establishing a new state-of-the-art. Code is available at https://github.com/jiequancui/Representation-Learning-As-Conditional-Generation.
