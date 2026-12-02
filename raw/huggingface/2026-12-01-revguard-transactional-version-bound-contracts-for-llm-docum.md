---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.656435+00:00
arxiv_id: 2611.40161
url: https://huggingface.co/papers/2611.40161
arxiv_url: https://arxiv.org/abs/2611.40161
date: 2026-12-01
---

# RevGuard: Transactional, Version-Bound Contracts for LLM Document Editing

Large language model (LLM) agents increasingly modify persistent shared artifacts, but natural-language instructions do not define safe write authority when a workspace changes between read and commit. We present RevGuard, a transactional layer that compiles instructions into immutable, version-bound edit contracts and commits only the exact previewed state. Across 144 episodes on licensed, compilable LaTeX repositories, every episode terminated and no injected fault committed. An LLM compiler proposes contracts, an independent LLM verifier reviews them, and deterministic projection installs least privilege. Evaluation separates setup reliability, commit safety, and task utility. Verification improved normalized authorization in 7/48 paired contracts without observed protection loss, but did not establish a task-utility benefit: verified and compiler-only contracts succeeded in 46/48 episodes, and strict non-inferiority remained unresolved. In a descriptive 900-cell cross-model stress test, contract protocols committed zero faults, unmanaged patching baselines committed over one hundred each, and safe whole-file replacement succeeded in under five percent of tasks. One fail-closed setup left the stress test inconclusive; a versioned repair passed targeted compatibility tests. A Git three-way baseline produced 176 clean merges across 180 episodes, yet committed 123 controlled faults. These results support containment of tested faults in localized LaTeX edits, not semantic or factual correctness.
