---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.652851+00:00
arxiv_id: 2611.37727
url: https://huggingface.co/papers/2611.37727
arxiv_url: https://arxiv.org/abs/2611.37727
date: 2026-12-01
---

# Granite Docling V2: Technical Report

We present Granite Docling V2, a family of two compact vision-language models, Granite Docling V2 500M and Granite Docling V2 2B, designed around one principle: a document's representation should preserve its structure as well as its text. Each model converts a page image directly into DocLang, a structured markup language in which every element carries its type, its position on the page and its place in the reading order, from headings, paragraphs and inline math to tables with full cell structure, formulas, code, nested lists, pictures and their captions. DocLang is also designed for compact tokenization: for instance, location coordinates map to single tokens, and structures like tables take fewer tokens than in HTML. The same representation is used for annotation, training and evaluation. Our data is labeled and curated in DocLang; both models are trained in four stages: vision-language alignment through captioning, document pre-training that teaches page-to-DocLang conversion under a resolution and context curriculum, supervised fine-tuning, and reinforcement learning with verifiable rewards computed on the DocLang output. The 2B model is built from Granite 4.0 1B, pruned and distilled for faster decoding; the 500M model is built from Granite 4.0 350M and adds a learned density router that allocates additional vision tokens only to dense pages. For reinforcement learning we introduce element-level credit assignment, prefix-conditioned rollouts and a validity gate. Finally, we describe our evaluation framework, which annotates benchmarks natively in DocLang and builds on the same representation as the models, so that every system is scored on the full structure of a page rather than on flattened text. Because we revise the ground truth of public benchmarks, these scores are not comparable with those reported on the original benchmarks.
