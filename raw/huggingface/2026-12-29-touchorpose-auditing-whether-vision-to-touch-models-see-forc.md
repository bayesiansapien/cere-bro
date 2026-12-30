---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.44071
url: https://huggingface.co/papers/2612.44071
arxiv_url: https://arxiv.org/abs/2612.44071
date: 2026-12-29
---

# TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose

Robots increasingly learn from human video, which shows how hands move but not how hard they press. Vision-to-touch models promise to supply this missing signal by predicting pressure from egocentric video. Yet it is unclear whether what they predict is touch at all. Pressure is correlated with hand pose, since a closed hand usually presses, so a model can score well by reading pose alone. Current metrics cannot tell the difference: on EgoTouch, one constant map per hand earns 66% of the best model's overlap score. We present TouchOrPose, a diagnostic benchmark that tests whether predicted touch goes beyond hand pose. It consists of (1) 99,374 pairs of moments in which a hand has nearly the same estimated pose but presses differently, and asks which one presses harder; (2) two references, a pose-only model and each model retrained without images, to measure what the images add; and (3) a motion-capture check that exposes gains that are only pose missed by the video-based estimator. The benchmark revises what two recent models appear to do. HOPE and TouchAnything rank 70% and 75% of pairs correctly, against 55% for pose alone, and both lose accuracy without images. But where motion capture exists, averaging the pressure of the most similar recorded poses, without images, beats HOPE and is on par with TouchAnything. When captured poses match, images still help both models, but only TouchAnything clearly beats this search. We argue that a vision-to-touch model should be credited only for what it predicts better than hand pose alone. We release our toolkit so that this can be checked before predicted touch is used to train robots. Page: https://reaganwu.github.io/TouchOrPose Code: https://github.com/ReaganWu/TouchOrPose Demo: https://huggingface.co/spaces/ReaganWZY/TouchOrPose-demo
