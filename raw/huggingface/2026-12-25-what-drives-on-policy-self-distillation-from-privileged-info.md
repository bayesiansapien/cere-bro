---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.40749
url: https://huggingface.co/papers/2612.40749
arxiv_url: https://arxiv.org/abs/2612.40749
date: 2026-12-25
---

# What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic Contrast

On-Policy Self-Distillation (OPSD) offers an appealing approach to improving the reasoning capabilities of large language models by leveraging privileged context, such as reference solutions or environment feedback. However, recent studies show that such context does not reliably improve reasoning and can even degrade performance. To understand the underlying mechanism of OPSD, we systematically examine how different forms of privileged context affect training performance. Intriguingly, we uncover the Epistemic Contrast Law: the difference in the level of reflection between teacher and student, measured before training, strongly predicts the student's performance after training. This shows that reflection contrast, rather than solution content, governs the effectiveness of OPSD, while single-context distillation remains capped by the teacher. Building on this, we propose Epistemic Contrastive Self-Distillation (EpiC), which contrasts a frozen model under deliberative and direct contexts to form a static target without reference solutions or verifiers. Within a unified optimization framework, we theoretically show that EpiC preserves strict convexity with a unique optimum beyond a single teacher, and that its closed-form target avoids iterative repulsive drift. Across 14 configurations spanning six models, three families, and four regimes, EpiC consistently improves over base models and outperforms standard OPSD, surpassing native thinking baselines on competition math in cross-mode distillation while generalizing across reasoning domains.
