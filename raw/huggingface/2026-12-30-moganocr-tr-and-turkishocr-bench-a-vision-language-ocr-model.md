---
source: farmer/huggingface
farmed: 2026-12-31T10:38:00+05:30
arxiv_id: 2612.41708
url: https://huggingface.co/papers/2612.41708
arxiv_url: https://arxiv.org/abs/2612.41708
date: 2026-12-30
---

# MoganOCR-TR and TurkishOCR-Bench: A Vision-Language OCR Model and a Page-Level Benchmark for Turkish Document Parsing

Open OCR models are trained mostly on English and Chinese documents, and the small ones make many errors on Turkish letters, handwriting and degraded scans. Metrics based on edit distance average these errors out. On a page of 2,000 characters, 32 wrong characters lower the score by only 1.6 points. In our data, about 41 percent of the errors on Turkish characters turn one valid word into another, which a spell checker does not catch. We present a model and a benchmark for Turkish document OCR. MoganOCR-TR is a 2B-parameter vision-language model that converts a page image into Markdown with HTML tables and LaTeX formulas. It was obtained by fine-tuning all weights of Qwen3.5-2B on 357,763 samples, 77 percent of them Turkish. TurkishOCR-Bench contains 488 difficult pages from 368 documents in 10 categories, with transcriptions checked word by word by three annotators. The benchmark score is the mean of a text, a table and a formula component. The text component combines the pass rate of automatic unit tests with an estimate of how much correction a page needs. We evaluate 18 models. GPT-6.1 Sol has the highest score (96.2). MoganOCR-TR scores 89.9, compared with 51.0 for its base model, and ranks fourth overall and second on text. Model weights, page images, unit tests and all model outputs are publicly available.
