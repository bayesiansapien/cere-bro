---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.27258
url: https://huggingface.co/papers/2612.27258
arxiv_url: https://arxiv.org/abs/2612.27258
date: 2026-12-18
---

# Understudy: Training-Free IP Protection for Text-to-Image Generation by Reference-Based Early Audit and Escalating Repair

We propose Understudy, a training-free method that prevents text-to-image models from generating a protected IP, such as a copyrighted character, while preserving the rest of the user's request and IP-unrelated outputs. We identify saturated prompts, which produce the IP for nearly every seed, whether they name it (named) or only describe its attributes (attribute-based). On these prompts, steering the generation away from the IP is not enough to avoid it, and a protection must provide an alternative condition that specifies what should appear in place of the IP. Prompt rewriting and anchor-based concept erasure provide such a condition, but rewriting often leaves the IP on attribute-based prompts, and erasure can degrade IP-unrelated outputs. Understudy instead modifies each prompt only as much as needed to avoid the IP. It audits each candidate image at an early generation step against a few reference images of the IP. It regenerates only the rejected candidates, first with a rewritten prompt and then with image anchors that specify an alternative appearance. Experiments with FLUX.1-dev show that Understudy achieves IP detection rates 2.5 to 5.5 times lower than the best baseline on saturated prompts, while preserving most of the request and IP-unrelated outputs. It also protects characters that no LLM or VLM can name, on which every baseline leaves the IP far more often. Code and demo are available at: https://ahykw.github.io/understudy/
