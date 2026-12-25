---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.37032
url: https://huggingface.co/papers/2612.37032
arxiv_url: https://arxiv.org/abs/2612.37032
date: 2026-12-24
---

# Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation

Human egocentric video captures dexterous manipulation at scale. Robots learning from it need supervision for hand-object approach, contact onset, and changes in tactile response during contact. Touch-AoE unifies this supervision using measured geometry and touch. We define the Ego Hand Interface (EHI) to represent hand pose, a surface interaction field (SIF), contact, and relative tactile response on a shared hand mesh. We introduce FeelFormer, a model that jointly predicts these fields for both hands from four consecutive RGB frames and camera intrinsics. We train it using hand poses, object motion capture, and tactile glove measurements synchronized with egocentric video. Our public evaluation spans 14 datasets. Bidirectional appearance pairing and regional contrastive learning reduce aligned joint error by 2.0 mm on real gloved video and raise response cIoU by 9.0 percentage points on edited bare-hand video. FeelFormer improves response vIoU over tactile specialists. Two high-precision systems provide geometry and touch for Touch-AoE GT. Qualitative examples on in-the-wild egocentric video show FeelFormer generalizing to novel objects in unseen scenes. We validate the transferability and scaling effects of FeelFormer Annotations for tactile forecasting on a physical dexterous hand. We publicly release FeelFormer, Touch-AoE GT, and FeelFormer Annotations.
