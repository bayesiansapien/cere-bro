---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.21000
url: https://huggingface.co/papers/2612.21000
arxiv_url: https://arxiv.org/abs/2612.21000
date: 2026-12-16
---

# I-WAM: Data-Efficient In-Context Learning from Human Videos with Supervised Interaction Tokens

In-context robot imitation asks a policy to perform the manipulation task shown in a single human video within its own workspace, without updating weights at test time. Current world action models condition directly on raw human videos and infer the demonstrated interactions only indirectly through future-frame and action losses, which forces them to rely on large robot pretraining corpora and extensive human-robot paired datasets. We introduce I-WAM, a world action model that supervises these interactions explicitly. Given a human demonstration, I-WAM extracts structured tokens covering the interaction region (hand and object locations and appearances), interaction state (binary hand opening), and interaction relation (pairwise relative positions and their temporal changes). Each token group is trained with a dedicated auxiliary head using labels generated automatically from paired recordings, requiring no manual annotation. Conditioned on these global tokens together with progress-aligned local demonstration frames, the world model predicts robot dynamics and decodes closed-loop actions. To encourage reliance on cross-embodiment prompts, we use a progressive training schedule that transitions from robot to human prompts, masks the demonstrator's hand, up-weights contact regions, and swaps demonstrations across target locations, so deployment requires only a single human RGB video. Main training uses approximately 4.4K paired human-robot videos with no extra robot trajectories. After shared platform-specific post-training, I-WAM achieves 51.7% success on unseen RoboTwin 2.0 tasks prompted by recorded human videos; removing interaction supervision lowers success by 18.4 points, with larger drops as paired data shrinks. On a physical robot, I-WAM reaches 57.4% average success across 10 unseen manipulation tasks.
