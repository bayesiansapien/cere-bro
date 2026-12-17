---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.22573
url: https://huggingface.co/papers/2612.22573
arxiv_url: https://arxiv.org/abs/2612.22573
date: 2026-12-16
---

# 360°-JEPA: Latent Prediction Is All You Need

Can plain pretrained visual encoders master 360^circ panoramic geometry through latent prediction alone? On a sphere, 3D camera rotation neither occludes surfaces nor depends on scene depth: every viewing direction retains its physical identity while undergoing nonlinear deformation on the 2D equirectangular grid. Exploiting this exact ray correspondence, 360^circ-JEPA adapts unmodified visual encoders to unlabeled panoramas via a remarkably simple objective---predicting momentum-teacher representations along aligned physical rays, instantiated as either continuous embeddings or learned prototype distributions. One pass over 85k panoramas takes just 1.5 GPU-hours, leaves deployment inference cost unchanged, and more than doubles polar semantic retention while boosting depth accuracy by over 10 points on DINOv3-L. Disentangling target form from coordinate transport reveals that predicting already visible rays across rotated frames drives most of the gain by directly suppressing projection-induced feature drift. Without task priors or architectural customization, the same recipe improves rotated segmentation across 15 of 16 diverse pretrained backbones---and even upgrades task-distilled panoramic encoders---while scaling monotonically across six DINOv3 capacities from 21M to 6.7B parameters to reach 54.98 upright and 54.49 rotated mIoU, virtually closing the orientation gap. Finally, we introduce 360RepBench, evaluating frozen representations across 14 perception, geometric, and restoration tracks powered by our 30,000-pair PanoEnhance-10K dataset.
