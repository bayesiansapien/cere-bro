---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.25016
url: https://huggingface.co/papers/2612.25016
arxiv_url: https://arxiv.org/abs/2612.25016
date: 2026-12-16
---

# IDEdit: IDentity-Preserving Post-Training for Faithful Video Editing

Instruction-based video editing requires executing the desired transformation while preserving the underlying content, structure, and motion of the source video. However, existing evaluation and reward signals struggle to distinguish intended edits from unintended changes. Vision-language models often overlook subtle spatial and temporal distortions, while pixel-based metrics penalize legitimate appearance transformations. To address these limitations, we introduce IDEdit, a task-aware, 4D-informed preservation score that explicitly evaluates regional appearance preservation and spatiotemporal structural consistency. By leveraging spatial masking, monocular depth estimation, and optical flow, IDEdit provides preservation signals that remain reliable under substantial appearance transformations. Moreover, beyond evaluation, we leverage these signals to improve video editing through preservation-guided data curation and reinforcement fine-tuning (RFT), where our 4D preservation score serves as a reward alongside instruction-following feedback. Across roughly 2,000 edited videos, IDEdit achieves the highest preservation failure detection AUROC among automatic metrics (0.835 overall), while showing stronger alignment with human preservation judgments across local and global edits. At the same training budget of 200K video pairs, filtering with IDEdit raises Kiwi-Edit's FiVE-Bench editing accuracy from 42.4% to 58.2% and reduces perceptual error in unedited regions. As an RFT reward, IDEdit nearly halves structure distance relative to base Kiwi-Edit (85.48 to 43.57). Human evaluators also favor the resulting edits for preservation, with a net preference margin of 35.8 percentage points over the base model.
