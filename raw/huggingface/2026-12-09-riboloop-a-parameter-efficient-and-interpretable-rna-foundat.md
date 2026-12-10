---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.12434
url: https://huggingface.co/papers/2612.12434
arxiv_url: https://arxiv.org/abs/2612.12434
date: 2026-12-09
---

# RiboLoop: A parameter-efficient and interpretable RNA foundation Model

RNA language models learn from unlabeled sequences to predict RNA structure, interactions, and function. However, how these different types of biological information emerge during computation remains unclear. Here, we introduce RiboLoop, a family of RNA foundation models that repeatedly apply shared Transformer layers, enabling greater computational depth without additional parameters while allowing representations traceable across successive loops. Across 31 non-coding RNA assays, RiboLoop models ranked first and second overall in zero-shot prediction of mutation effects on RNA activity. The top-ranked RiboLoop model outperformed Evo 2 (40B) using approximately 1/260 as many parameters while maintaining high inference throughput. With identical small predictors trained on each model's frozen representations, RiboLoop predicted secondary structure best on three of four standard test sets, and led in protein-binding prediction (22 data sets), non-coding RNA classification, and splicing-event prediction. Beyond performance, sparse autoencoder analyses identified features associated with RNA function, structure, and molecular interactions. Tracing representations across loops further revealed distinct computational trajectories: RNA function predictions approached final performance within the first few loops, whereas secondary structure predictions improved more gradually. Results establish that RiboLoop is parameter-efficient for RNA property prediction and for investigating how functional and structural information emerges through iterative computation, with potential in drug discovery and therapeutic design.
