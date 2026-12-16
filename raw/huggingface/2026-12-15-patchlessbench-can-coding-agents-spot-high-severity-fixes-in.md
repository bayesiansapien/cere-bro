---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.13924
url: https://huggingface.co/papers/2612.13924
arxiv_url: https://arxiv.org/abs/2612.13924
date: 2026-12-15
---

# PatchlessBench: Can Coding Agents Spot High-Severity Fixes Inside the Patchless Window?

When a vulnerability in open-source software is fixed, the fix is committed in public before anyone announces it. Until the advisory appears, the fix is visible to everyone and flagged to no one. This is the patchless window: attackers can read the commit and work out the vulnerability, while the scanners defenders rely on wait for the advisory and stay silent. For recent high-severity fixes the window is almost always open, and most of their commit titles give no hint that the change is a security fix. PatchlessBench measures whether coding agents can find such fixes inside the window: each task gives an agent five repositories and 200 recent commits and asks it to raise the high-severity fixes among them, 89 in all. We evaluate eight agent configurations over three attempts each and report recall with precision beside it. Even the best agent misses 59% of the fixes, and 31 of the 89 are raised by no agent in any attempt. Reading the code is not what stops them: 22 of those 31 had at least 90% of their changed code displayed to an agent at least once.
