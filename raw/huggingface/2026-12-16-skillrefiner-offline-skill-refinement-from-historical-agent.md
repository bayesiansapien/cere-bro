---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.22969
url: https://huggingface.co/papers/2612.22969
arxiv_url: https://arxiv.org/abs/2612.22969
date: 2026-12-16
---

# SkillRefiner: Offline Skill Refinement from Historical Agent Traces

Skills capture procedural knowledge that helps agents solve complex tasks. Existing skill-refinement methods improve these instructions by generating new rollouts with candidate skills, which can be costly or impractical when environments are not replayable or supervision arrives only after deployment. We introduce SkillRefiner, an offline method that refines deployed agent skills from historical execution traces and observed outcomes. SkillRefiner summarizes long trajectories, clusters recurring behaviors and failure modes, and derives targeted edits from each cluster. Successful clusters reinforce effective behavior, while failure clusters produce guardrails and procedural corrections that are checked against supporting evidence. We evaluate SkillRefiner on spreadsheet manipulation, mathematical reasoning, and production pull-request review. SkillRefiner improves over both LLM- and human-authored skills across all settings while using 1.4-42x fewer refinement tokens than competing refinement methods.
