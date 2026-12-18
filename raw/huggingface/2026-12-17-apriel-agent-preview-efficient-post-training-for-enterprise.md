---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.160124+05:30
arxiv_id: 2612.25636
url: https://huggingface.co/papers/2612.25636
arxiv_url: https://arxiv.org/abs/2612.25636
date: 2026-12-17
---

# Apriel Agent Preview: Efficient Post-Training for Enterprise Agents

We introduce Apriel Agent Preview, an open-weight enterprise agent post-trained from google/gemma4-26B-A4B-it. Our post-training recipe strengthens enterprise performance on a modest compute budget (approximately 12,500 GPU-hours) while retaining the base model's broader capabilities. Our approach focuses on choosing the right tasks and maximizing their supervision signal. We use AutoSynthData, an agentic task generation pipeline that creates verifiable problems targeting specific capability gaps, prioritizing tasks with controlled difficulty to maximize the learnable signals. Using tasks with different difficulties, we stage training so that harder and more specialized tasks build on a shared foundation. Distillation and merging then combine specialist improvements into one model. Apriel Agent outperforms Gemma on single- and cross-application workflows, policy-governed customer service, knowledge-grounded technical support, and spreadsheet analysis. Across workflow automation, enterprise operations, and customer service benchmarks, it surpasses both a peer-sized and a much larger Western open-weight model while retaining Gemma's broader capabilities on control evaluations. We release the model weights under the MIT license alongside an interactive playground for testing Apriel Agent on enterprise applications.
