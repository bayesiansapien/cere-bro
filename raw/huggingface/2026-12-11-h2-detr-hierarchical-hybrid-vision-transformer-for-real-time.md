---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.14489
url: https://huggingface.co/papers/2612.14489
arxiv_url: https://arxiv.org/abs/2612.14489
date: 2026-12-11
---

# H2-DETR: Hierarchical Hybrid Vision Transformer for Real-Time Object Detection

Distillation from large pretrained vision transformers (ViTs) has made compact ViT backbones competitive for real-time object detection. Yet among the real-time DETRs we compare, ViT-based models tend to lag behind their CNN-based counterparts on small objects at comparable overall accuracy. This gap motivates us to rethink the feature hierarchy of compact ViTs, given the importance of multi-scale representations, particularly high-resolution features, for small-object detection. We introduce H2-DETR, a real-time detector built upon a hierarchical hybrid ViT backbone, which learns fine-scale features directly through high-resolution convolutions and uses global self-attention at coarser resolutions to capture context efficiently. To distill this multi-scale backbone from a plain ViT teacher operating on a single spatial grid, we interpolate features from multiple backbone stages to a common spatial resolution and jointly align them with those of the teacher. On VisDrone, where small objects predominate, the small and medium variants improve AP over ECDet by 3.0 and 3.6 points, respectively. H2-DETR establishes a new state of the art in real-time object detection on COCO. With Objects365 pretraining, H2-DETR improves COCO small-object AP (AP_S) over ECDet by 2.1--3.0 points across four model sizes. Notably, H2-DETR-X achieves 61.0 box AP on COCO, surpassing RF-DETR-2X by 0.9 points with only 41% as many parameters and 1.68times faster inference speed. It also achieves 51.1 mask AP on COCO instance segmentation, surpassing all existing real-time methods.Code and pretrained models are available at https://intellindust-ai-lab.github.io/projects/H2-DETR/.
