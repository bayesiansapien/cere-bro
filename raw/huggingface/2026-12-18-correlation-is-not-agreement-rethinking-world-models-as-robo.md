---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.26425
url: https://huggingface.co/papers/2612.26425
arxiv_url: https://arxiv.org/abs/2612.26425
date: 2026-12-18
---

# Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators

Action-conditioned world models are increasingly used to evaluate robot policies without real rollouts, and recent systems report near-perfect correlation between imagined and real success rates. Yet prior work scores open-loop replay by video fidelity and closed-loop rollouts by aggregate correlation, leaving unclear whether individual verdicts agree with the real robot and which imagined rollouts can be trusted. We introduce TwinTrial, a paired protocol on a Franka DROID setup in which open-loop replay and closed-loop rollouts start from the initial frames of the same 419 real trials of three policies and are scored by one judge calibrated on real video (97.1% agreement with human labels). To study what makes such an evaluator reliable, we design Ego-100k, a world model pretrained on egocentric human video that needs no camera calibration. With its controlled variants and Ctrl-World as an external reference, it separates the effects of human-video pretraining, post-training length, and real policy rollouts. We find that correlation is not agreement: a world model can rank policies in the exact real order (τ=1) while getting 46% of its verdicts wrong and underestimating success rates by 43 points. Even on measured motion, world models reproduce only 39-61% of real verdicts, and almost all errors are real successes rendered as clean failures, contrary to the optimism reported in prior work. In closed loop, agreement is only 48-52%, well below the 71% between repeated real trials. Human-video pretraining and longer post-training reduce these false failures, and real policy rollouts improve agreement in the setting they come from. Finally, single-rollout trust signals catch degraded videos and hesitant verdicts but miss the clean false failures on which the judge is most confident, so they must be validated against real outcomes for each world model.
