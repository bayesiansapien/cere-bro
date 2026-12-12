---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.15464
url: https://huggingface.co/papers/2612.15464
arxiv_url: https://arxiv.org/abs/2612.15464
date: 2026-12-11
---

# Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast

Character image animation aims to animate a character in a still image using the motion from a reference video, and existing methods are designed to reproduce this motion faithfully. However, creators often need to modify specific motion attributes in real-world videos, such as the direction of movement or the pose of a limb, while preserving the rest of the motion. We present EditAnimate, a method that follows the reference video while making edits specified by a text instruction. We find that naively fine-tuning video generative models on pairs of videos with and without the requested edits leads to a failure we call the reference shortcut: the model tends to copy the reference motion and ignore the instruction. It occurs because the image and the reference video determine most of the target video, allowing the model to achieve a low training loss without following the instruction. To address this problem, we propose the instruction contrast, an additional term in the flow-matching objective that encourages the model to focus on fine-grained motion differences induced by the text instruction. Although fine-tuned only on rendered videos, EditAnimate generalizes to real people and filmed motions, as well as to cartoon and animal characters. On in-the-wild videos, it makes the requested edits while preserving the remaining reference motion better than all compared methods, including commercial systems.
