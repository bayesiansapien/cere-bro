---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10781
url: https://huggingface.co/papers/2612.10781
arxiv_url: https://arxiv.org/abs/2612.10781
date: 2026-12-08
---

# The Illusion of Success: Why Valid Demonstrations Break Visuomotor Policies

Task success is the standard filter for keeping robot demonstrations. Yet successful demonstrations can still make strong visuomotor policies freeze in place or fail under new camera views. Our key insight is that task success verifies only open-loop action completion and leaves closed-loop visual observations unchecked. In this paper, we move beyond outcome-only filtering to formalize closed-loop reliability, revealing why outcome-valid demonstrations still break visuomotor policies and establishing principled criteria to prevent these failures. In time, a pause reaching one action-chunk execution window pairs a still image with zero motion. Executing zero motion leaves the image unchanged, locking the robot in a Freezing Trap. In space, generalizing to large camera shifts requires both true 3D perspective and object visibility. While 2D edits lack 3D parallax, naive 3D re-rendering preserves physical success yet clips key objects out of frame, leaving the policy visually blind. We introduce an annotation-free framework combining pause trimming, visibility-guarded viewpoint re-rendering, and test-time sampling with no new data. During offline curation, pause trimming keeps pauses below the execution window, and viewpoint re-rendering rejects 3D views clipping key objects. At deployment, test-time sampling draws multiple action chunks from frozen weights to escape residual freezing without retraining. Experiments across LIBERO, LIBERO-Plus, RoboCasa365, and a physical Franka FR3 arm show that our framework eliminates the Freezing Trap across π_{0.5}, GR00T N1.7, and OpenWAM, surpasses native baselines under severe camera shifts, and delivers consistent gains in real-human teleoperation and physical manipulation. Code will be released soon.
