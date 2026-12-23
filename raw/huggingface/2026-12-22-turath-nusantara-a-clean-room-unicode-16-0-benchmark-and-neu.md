---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.34617
url: https://huggingface.co/papers/2612.34617
arxiv_url: https://arxiv.org/abs/2612.34617
date: 2026-12-22
---

# Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul

Southeast Asian Islamic textual heritage, spanning unvocalized Classical Arabic (Kitab Kuning Gundul), Javanese/Sundanese/Madurese Aksara Pegon, Malay Aksara Jawi, and Pesantren interlinear grammatical glosses (Makna Gandul / rumuz), remains severely underserved by modern large language models (LLMs). Existing benchmarks fragment this ecosystem into disconnected silos: indigenous script benchmarks evaluate OCR and transliteration without Classical Arabic diacritization (Auto-Tashkeel) or Makna Gandul parsing, while Arabic diacritizers silently corrupt Pegon and Jawi codepoints (collapsing Pegon ga U+06AE vs. DBP Jawi U+0762, Pegon nya U+06D1 vs. Jawi U+06BD, or stripping the official Unicode 16.0 Pegon pepet U+0897). We introduce Turath-Nusantara v0.2, a clean-room Apache-2.0 benchmark of 240 balanced items across 4 tracks paired with a zero-dependency deterministic symbolic toolkit (turath_nusantara.py, 34/34 unit tests, 240/240 oracle self-test PASS) and a Neuro-Symbolic Guarded Auto-Tashkeel pipeline. Evaluating 4-bit open-weight models across NVIDIA L4 (aisingapore/Qwen-SEA-LION-v5-9B, NF4) and Apple M4 (mlx-community/Qwen3-8B-4bit, MLX) on v0.2 (n=240) exposes severe pure-LLM failure modes: zero-shot overall exact accuracy reaches only 23.75% (SEA-LION) and 9.17% (Qwen3), with 5.00% Unicode 16.0 script normalization and base consonant hallucination on 23.3%-31.7% of Auto-Tashkeel items. Integrating our Neuro-Symbolic Guard raises overall exact accuracy to 82.08% (+58.33 pp) and 77.50% (+68.33 pp), enforces 100.00% consonant integrity, and cuts Auto-Tashkeel DER by 21.4% relative overall (0.2215 to 0.1742) and 32.6% relative on Arabic-Pegon/Jawi code-switched lines (0.4222 to 0.2847).
