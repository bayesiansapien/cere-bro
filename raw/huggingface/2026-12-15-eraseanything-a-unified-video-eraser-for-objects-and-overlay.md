---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.20776
url: https://huggingface.co/papers/2612.20776
arxiv_url: https://arxiv.org/abs/2612.20776
date: 2026-12-15
---

# EraseAnything: A Unified Video Eraser for Objects and Overlays

Removing a selected object can also require removing its shadow or reflection outside the mask, whereas an instruction to erase an overlay may leave its location entirely unspecified. We present EraseAnything, which conditions full-frame reconstruction on spatial or semantic selection and learns complete edits from incomplete cues using paired clean videos. Source--clean differences strengthen supervision for associated changes beyond the selected object, while a training-only occupancy head teaches generator features to localize targets without spatial input. Separate source, selection, and reconstruction token streams interact through asymmetric attention, allowing reconstruction to read scene evidence while keeping conditioning features independent of the noisy state. Both tasks share one set of weights trained through the four Euler updates used at inference. Because these updates remain connected, the final reconstruction loss reaches earlier predictions through later states, while intermediate clean estimates and latent-frame differences supervise appearance and motion. We further construct EraseKeep-Bench, comprising 1,200 paired variants of 200 backgrounds across six tasks and nine languages, with exact overlay supports and identity controls to measure erasure and preservation separately. EraseAnything achieves the highest PSNR on ROSE and VOR-Eval and leads mixed-overlay erasure and preservation on EraseKeep-Bench.
