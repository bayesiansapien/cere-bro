---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.07018
url: https://huggingface.co/papers/2612.07018
arxiv_url: https://arxiv.org/abs/2612.07018
date: 2026-12-08
---

# Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought

Accurate Oracle Bone Inscriptions (OBI) interpretation often involves progressive visual focusing and contextual reasoning, characteristics commonly observed in expert workflows. While recent Multimodal Large Language Models (MLLMs) demonstrate promising OBI understanding capabilities, their holistic perception paradigm tends to process the entire rubbing as a monolithic visual input, overlooking the intrinsic reading order of the inscribed characters. To address this problem, we construct OBI-GCoT, a large-scale grounded Chain-of-Thought (CoT) dataset for advancing MLLMs on OBI understanding tasks, which comprises 17,491 OBI rubbings with over 181k character-level annotations, featuring intermediate bounding boxes, punctuation, and reading orders highlighting key grammars essential for interpreting OBI sentences. Based on this, we build an instruction-tuning corpus with diverse step-wise reasoning styles as the intuitive basis for improving MLLMs' interpretation performance. Importantly, we propose OBIVR, a multi-stage training framework that models expert-style OBI interpretation by progressively attending to and rearranging OBI context regions. Extensive experiments demonstrate that our framework significantly outperforms cutting-edge MLLMs, achieving nearly doubled performance gain across multiple OBI tasks. These results validate the potential of OBI-GCoT and OBIVR in facilitating the development of trustworthy AI-assisted OBI interpretation systems. Dataset and code will be available at https://github.com/OBI-Future/OBI-GCoT.
