---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.40397
url: https://huggingface.co/papers/2611.40397
arxiv_url: https://arxiv.org/abs/2611.40397
date: 2026-12-02
---

# LiveCraft: Benchmarking Long-Horizon Visual Agents in Real-Time Open Worlds

Large language model (LLM) agents often work in stable workspaces that remain unchanged while they think. However, many real-world tasks require real-time perception and interaction with dynamic environments. To evaluate this capability, we introduce LiveCraft, a benchmark for long-horizon visual agents in real-time open worlds. Built on the open-world game Minecraft, LiveCraft contains eight survival stages, a continuous mainline, and 70 community maps. The default task set, LiveCraft-Lite, contains the stages, the mainline and 20 Lite maps, and LiveCraft-Full adds the other 50 maps. The survival tasks follow the progression toward defeating the Ender Dragon, with checkpoints from built-in advancements and task-specific goals. Community maps add parkour, mazes, dropper challenges and puzzles with different task demands on reaction speed and memory. In the primary Screen real-time (Screen-RT) setting, agents access the game only through screenshots and keyboard-mouse actions while the world keeps running, and a separate verifier checks progress directly from the game's world state. We evaluate four frontier agent systems built on Claude Code and Codex. Under Screen-RT, Claude Opus 5.5 with Claude Code achieves the highest mean scores, 30.3 on the stages and 10.8 on the Lite maps out of 100. Pausing the world tends to lower the death rate per hour of game time. Basic tools, which replace screenshots and keyboard-mouse control with tool calls, raise real-time stage scores to 1.7-2.7x those of Screen-RT. Together, these results show that current agent systems still have substantial room for improvement in long-horizon visual interaction with real-time open worlds.
