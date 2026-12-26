---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.41291
url: https://huggingface.co/papers/2612.41291
arxiv_url: https://arxiv.org/abs/2612.41291
date: 2026-12-25
---

# 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements

Coding agents can now turn natural language descriptions into playable 3D games. Over many turns of dialogue, users add new requirements and revise or withdraw earlier ones. Testing the latest request can miss a broken feature. Reusing every earlier test can penalize a change the user requested. We introduce 3DGameAgentBench, a benchmark that follows 65 browser-based 3D games through 529 user requests. For each saved build, the request history determines which behaviors to test and what each test should expect. We rank agents on the delivered games and replay selected tests across builds to determine when failures first appear and whether requested changes persist. Among 25 agent configurations, the top two switched places when we added tests for earlier requirements still in force. We evaluated 1,525 builds with both earlier and final-turn tests. Of the 53 that passed every final-turn test, 25 failed at least one earlier test. In a separate study of 19 rule changes, 72 of 76 runs met the new rule when it took effect. All 72 met it at every subsequent check through delivery.
