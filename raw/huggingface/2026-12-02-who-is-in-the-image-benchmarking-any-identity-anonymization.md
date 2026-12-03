---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.01883
url: https://huggingface.co/papers/2612.01883
arxiv_url: https://arxiv.org/abs/2612.01883
date: 2026-12-02
---

# Who Is in the Image? Benchmarking Any Identity Anonymization in Multimodal Large Language Models

We study the novel problem of preventing identity leakage of any individual in Multimodal Large Language Models (MLLMs). To enable standardized evaluation in this new setting, we introduce TUTUS, a multimodal benchmark that assesses anonymization along three complementary desiderata: identity suppression, utility preservation, and robustness to malicious inputs. Using TUTUS, we conduct a systematic evaluation of both training-free and post-training alignment strategies for identity anonymization across six MLLMs. We find that popular training-free methods, e.g., face blurring or prompt engineering, are brittle and easily bypassed, despite appearing effective under isolated metrics. We then investigate post-training using the training split of TUTUS: a preference dataset used to align models toward identity anonymization. Extensive analyses on various alignment strategies applied to different components of the model reveal that (i) stronger instruction-following models are more vulnerable to simple prompt-driven jailbreaks; (ii) identity suppression effectiveness and robustness depend critically on where alignment is applied, with vision-encoder tuning providing the best performance trade-offs; (iii) direct preference optimization exhibits smaller average seen-unseen performance gaps than unlearning objectives in the evaluated celebrity setting. Code, artifacts, and data available at https://simonecaldarella.github.io/who-is-in-the-image.
