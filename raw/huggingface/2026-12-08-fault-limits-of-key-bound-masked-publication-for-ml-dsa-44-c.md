---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.08803
url: https://huggingface.co/papers/2612.08803
arxiv_url: https://arxiv.org/abs/2612.08803
date: 2026-12-08
---

# Fault Limits of Key-Bound Masked Publication for ML-DSA-44: Cross-ISA Counterexamples, Key Recovery, and a Hardened Release Decision

ML-DSA-44 implementations can write a candidate signature to a caller-visible buffer before local verification finishes. We compare direct publication, private staging and key-bound masked publication on emulated RV32IMC and Cortex-M3 binaries. A signature can pass public verification while its response is inconsistent with the signer's mask. Under predictable-seed faults in hedged signing, full recovery of the secret vector s_1 occurred in 800/800 trials across direct publication and private staging, and in 0/400 trials with key-bound masking. Separate tests nevertheless exposed complete candidates on all four tested binaries. We then evaluated two release decisions using private staging, a signer-side mask check and two fixed faulty candidates. With a single release comparison, 524,485 enumerated post-sign trials yielded 154 complete disclosures of the publicly valid, mask-inconsistent candidate and 10 of the invalid candidate. With a hardened release decision, none of 528,861 enumerated trials exposed a complete candidate, met the partial-exposure threshold or returned success. The hardening added 0.04-0.07 percentage points of guest-instruction overhead. Other buffer writes, corrupted lengths and halts still occurred. Lean 4 proofs cover stated arithmetic properties and a hand-transcribed model of the release decision. The experimental findings apply to the tested binaries under emulation.
