---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2611.36977
url: https://huggingface.co/papers/2611.36977
arxiv_url: https://arxiv.org/abs/2611.36977
date: 2026-12-10
---

# Fingerprints Run in the Family: Open-World Lineage Attribution of Generative Models

Many new image generators are fine-tuned from a small number of base models. While most image forensics methods focus on whether an image is real or generated, they do not tell us which generator produced it or how it relates to other models. Here we study this problem in an open-world setting: given a set of outputs, can we identify the registered generator or model family that produced them, or detect that they came from an unseen generator? We introduce LineagePrint, which projects frozen forensic features onto a subspace that separates registered generators and averages them into one fingerprint per set. We use outputs processed in the same way as the test set to center the fingerprint and calibrate the threshold for flagging unseen generators. On sets of 8 images, LineagePrint separates 29 unseen models from 12 registered generators with an AUROC of 0.89 across ten processing pipelines. The strongest out-of-distribution baseline reaches 0.82 with the same set averaging and centering. LineagePrint also outperforms the baselines on a second image dataset and on speech across codecs, and the false-alarm rate stays close to the target. Light descendants and weight merges are often attributed to their base model, while heavy style fine-tunes rarely are. Using the distance to a base model's fingerprint, we verify family membership for 25 documented relatives with an AUROC of 0.92. Models with the same architecture can have different fingerprints: Playground v2, trained from scratch on the SDXL architecture, is as far from SDXL as from SD1 and SD2. Changing only the decoder switches the attribution from SD1 to SD2. By contrast, SDXL, FLUX.1, and SD3.5 are still attributed to their original families when they use another family's autoencoder.
