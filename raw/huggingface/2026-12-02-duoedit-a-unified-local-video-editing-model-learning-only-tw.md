---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.35509
url: https://huggingface.co/papers/2611.35509
arxiv_url: https://arxiv.org/abs/2611.35509
date: 2026-12-02
---

# DuoEdit: A Unified Local Video Editing Model Learning Only Two Primitive Operators

Local video editing requires fine-grained subject control while harmonizing associated scene effects. These demands become more challenging when different edits involve multiple interacting subjects, yet high-quality paired training videos for such compositional edits are difficult to obtain. We show that compositional editing does not require compositional training data: it can emerge from learning only two primitive operators, removal and insertion, on simple paired videos. Based on this philosophy, we present DuoEdit, a unified local video editing model in which the two primitives are controlled by independent conditions. Because these conditions are independent, they can be activated together, so replacement and mixed multi-subject edits are performed zero-shot in a single inference run. Additionally, to accept unaligned appearance references as persistent context throughout diffusion, DuoEdit decouples appearance from spatial guidance and learns to route each reference to its target box trajectory using shared subject IDs, enabling precise spatial control over each subject. Experimental results demonstrate that DuoEdit matches or surpasses state-of-the-art performance on removal and insertion, while producing more reliable zero-shot compositional edits than mainstream unified video editing models and sequential editing baselines.
