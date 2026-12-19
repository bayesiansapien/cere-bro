---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.29253
url: https://huggingface.co/papers/2612.29253
arxiv_url: https://arxiv.org/abs/2612.29253
date: 2026-12-18
---

# Generative Verification of Evolving Code States for Early Feedback and RL Rewards

Code generation in competitive programming and repository-level engineering is a sequence of decisions over code states: complete programs, ongoing edits, and repository patches. Reinforcement learning with verifiable rewards improves these decisions beyond demonstrations when the policy gets reliable feedback before acting. At scale, short test prefixes leave candidates tied, deeper suites incur long latency tails, intermediate edits lack runnable entry points, and querying frontier models at every step is too costly. We turn this missing feedback into a reusable signal with CodeVerifier, a generative verifier that judges code states before final testing, outputting a rationale, repair-relevant line regions, and a verdict. Execution outcomes show whether a state succeeds, and successful repairs show where a failed state must change; a two-stage procedure projects this evidence into structured targets and optimizes verdicts and regions with separate field-wise signals. CodeVerifier beats size-matched prompting judges by 3.2 points, exceeds near-scale scalar reward models by over 12 points, and surpasses its 397B teacher at 9B. On LiveCodeBench residual errors, one 9B judgment matches eight extra tests; on the hardest TACO slice, matched-recall execution is 6.5x slower even with idealized 64-way parallelism. Used as a reward, it improves candidate selection, distinguishes successful edits, and raises final task success, filling the feedback vacuum and replacing repeated executions.
