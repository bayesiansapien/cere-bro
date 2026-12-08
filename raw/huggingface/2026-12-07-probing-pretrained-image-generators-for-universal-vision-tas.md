---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.045926+00:00
arxiv_id: 2612.04585
url: https://huggingface.co/papers/2612.04585
arxiv_url: https://arxiv.org/abs/2612.04585
date: 2026-12-07
---

# Probing Pretrained Image Generators for Universal Vision Tasks

Modern image generators are trained to follow text instructions, yet text alone struggles on vision tasks that demand exact pixel layouts and output formats. We hypothesize that such large-scale pretraining already gives these models broad visual knowledge, and that all we need is a better method to bring it out. In this research, we find that a good probing method can be as simple as modulating layer feature outputs while keeping all pretrained weights frozen. With guidance from even a single visual demonstration pair at test time, pretrained generators can be steered toward the desired output distribution. We create Generalist Vision Bench, collecting thirteen established vision tasks scored from 0\% (copying the input) to 100\% (ground truth). Our experiments show that with only 16 randomly chosen demonstration pairs, the average performance of six pretrained generators rises from 20\% to 55\% on validation and from 23\% to 57\% on test (17,511 queries). This simple probe also reveals interesting properties, including shared task structure and the ability to predict heavy fine-tuning rankings. Its potential is further validated on additional official vision benchmarks and more challenging tasks within and beyond vision tasks.
