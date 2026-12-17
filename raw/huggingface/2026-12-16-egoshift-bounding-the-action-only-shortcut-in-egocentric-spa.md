---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.20218
url: https://huggingface.co/papers/2612.20218
arxiv_url: https://arxiv.org/abs/2612.20218
date: 2026-12-16
---

# EgoShift: Bounding the Action-Only Shortcut in Egocentric Spatial Updating for Vision-Language Models

Robots and augmented-reality systems must track objects as their cameras move. A model may name an object correctly yet place it in the wrong direction after the camera turns. Recent benchmarks test this ability. They report one pooled accuracy per model, and guard against guessing with balanced answers, human references and text-only controls. By that measure the strongest models look close to solving the task. We show that a pooled score hides a failure those guards do not catch. These benchmarks ask where an object will be after a stated camera turn, and that turn alone rules out some answers. A model can therefore score well from the turn and never use the image. We call this an action-only shortcut. We present EgoShift, a benchmark of 12,786 questions in simulated indoor scenes. A model must match an object across two views, say where it lies after a stated turn, and judge whether it is visible, out of view, or hidden. Our main contribution is a test for the shortcut. The camera geometry determines which answers each turn can produce. We compute the highest score the shortcut can reach, then build every turn to sit exactly there. The test catches what the usual guards miss. An earlier version of our data looked balanced, yet a system that saw only the stated turn scored 72.3%. Across 36 systems, accuracy does not fall as the turn grows larger. At 90^circ and 180^circ no frontier configuration scores above 50%, and most give the same answer they give with no image. Trained annotators score far higher. A benchmark whose questions state an action should report accuracy per action. A pooled number reports progress that has not happened. The benchmark, model responses and audit code are public at https://github.com/UTSA-VIRLab/EgoShift.
