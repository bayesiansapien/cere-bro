---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.19103
url: https://huggingface.co/papers/2612.19103
arxiv_url: https://arxiv.org/abs/2612.19103
date: 2026-12-15
---

# RuqLM: What Scales in a Small Arabic Language Model? Surface Form and Lexical Diversity Saturate, Entity Persistence Scales

TinyStories showed that English language models of a few million parameters generate fluent stories and, under GPT-4 grading, that local grammar plateaus earlier than narrative consistency. Whether that order holds in Arabic is less clear: clitic attachment, gender agreement, and positional orthography make even the surface string costly to form, while 1-5 LLM-judge rubrics hit a ceiling on short synthetic stories. We train five Arabic Transformer language models from scratch across a 40x parameter range (0.74M to 29.89M) on a fixed 76.8M-token budget (six epochs over 50,003 synthetic Modern Standard Arabic stories), retrain all five models from a second random seed, and compare against a token-level 5-gram baseline and a high-learning-rate 0.74M control. On 50 human-rated corpus stories, a 70B LLM judge assigns 5.00 +/- 0.00 on grammar and consistency (ρ= 0.000) while inflating creativity by +1.48 points. We therefore measure scaling directly with deterministic rules on two axes: surface form and lexical diversity (positional orthography, syntactically locked gender agreement, and length-invariant MATTR-50), and discourse entity persistence (whether named characters are sustained beyond one mention). Across both seeds, the two axes separate. MATTR-50 stays flat from 0.844 ([0.839, 0.848]) at 0.74M to 0.840 ([0.835, 0.845]) at 29.89M, and orthographic plus agreement errors stay below 0.05 per 100 words across the five ladder rungs (0.052 in the high-LR control; 0.001 in the 5-gram baseline). Entity tracking scales with capacity: single-mention abandoned characters fall from 58.3% (5-gram) and 30.9% at 0.74M (19.9% at lr = 2e-3) to 6.9% at 29.89M (p = 0.0001; second seed: 20.0% to 9.9%, p = 0.0089), with <0.1% verbatim 12-gram corpus overlap. At fixed data, added parameters buy long-range entity tracking, not broader vocabulary or cleaner local surface form.
