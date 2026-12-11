---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.11116
url: https://huggingface.co/papers/2612.11116
arxiv_url: https://arxiv.org/abs/2612.11116
date: 2026-12-10
---

# ClickWise: From Target Presence to Actionability in GUI Grounding

GUI agents complete tasks by grounding each instruction to a click. Each click sets up the screen for the next step, so one wrong click can derail the whole task. An agent must therefore know not only where to click but also when not to click. However, existing grounding benchmarks focus on target localization and test refusal only when the target is missing, not when it is visible but blocked by a dialog or disabled. We introduce ClickWise, a benchmark of 3,473 instruction-screenshot pairs from 97 real applications, to evaluate grounding on actionability: a model should click a target if it is visible, reachable, and enabled in the current UI state, and refuse otherwise. Beyond refusal, ClickWise tests whether the model can recover actionability, for example by closing the dialog. Among 15 models, the GUI-specialized ones refuse up to 42% of Missing instructions but at most 2% of Blocked or Disabled ones. Yet the same models reject many of their own clicks on these targets when asked to judge them. Training-free Ground-then-Judge exploits this grounding-judgment gap, raising the average of click accuracy and mean refusal rate from 56.1 to 75.7 across all 15 models. These findings highlight the need to evaluate actionability in GUI grounding and show that models' own judgments can improve decisions to click or refuse. The benchmark and code are available at https://yoonsik-park.github.io/clickwise.
