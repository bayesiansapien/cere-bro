---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.20089
url: https://huggingface.co/papers/2612.20089
arxiv_url: https://arxiv.org/abs/2612.20089
date: 2026-12-16
---

# Visual Reasoning in Foundation Models: A Unified Decision-Theoretic Framework, Empirical Analysis, and Research Roadmap

When a model misreads a plot, should it inspect the legend at higher resolution or spend more time reasoning about the curves? The answer depends on which evidence the model has retained and how it uses that evidence. We survey visual reasoning as compute-constrained active perceptual inference, a sequence of decisions about what to observe, what to retain, and when to answer. This perspective connects five areas of research across multimodal training, latent reasoning, agentic vision, video understanding, and inference efficiency. We analyze how training signals can favor shortcuts, when latent states lose visual information, what bounded memory can preserve for future queries, and when another reasoning step can reduce accuracy. Our survey draws on 48 selected foundational works, 991 preprints indexed from May to November 2026, and 127 open-source repositories. Across 20 benchmarks, we distinguish tests of text-only performance from comparisons that change the visual evidence while keeping the question fixed. We propose measuring whether predictions respond correctly to changes in visual evidence and comparing methods under matched compute budgets. We close with six testable research questions for 2026-2028 and beyond, including when adaptive allocation of compute outperforms a tuned fixed policy. The corpus and analysis tools are available at https://github.com/isLinXu/awesome-visual-reasoning.
