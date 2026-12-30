---
source: farmer/huggingface
farmed: 2026-12-31T01:22:11+05:30
arxiv_id: 2612.40423
url: https://huggingface.co/papers/2612.40423
arxiv_url: https://arxiv.org/abs/2612.40423
date: 2026-12-28
---

# Where Ribs Meet Walls: Junction Evidence for CAD Agents on Partially Scanned Thin-Walled Parts

Coding agents can now write editable CAD programs for 3D scans, yet on thin-walled parts they get the overall shape right and the junctions wrong: where walls, ribs and bosses meet, fillets are left sharp, ribs stop short of their wall, and gussets go missing. Such errors barely change IoU or Chamfer distance, so neither the agent nor standard benchmarks see them. JunctionAgent makes the agent review its model junction by junction and gives it junction evidence for the review: a training-free tool that cuts every junction of the candidate across its seam, compares it with the scan, and returns one verdict per junction, stating where the scan cannot decide. To measure the effect we build TWJ: thin-walled parts with ground-truth junctions, a virtual scanner, and validated junction metrics. In paired tests fixed in advance, JunctionAgent makes 65% fewer junction errors than a frontier coding agent on 112 test parts (615 to 217) and raises the share of models with no junction error from 75% to 86%, at similar run time; existing reconstruction methods reach about 1%. The gain replicates on new parts and on nine part families written after the method was frozen. Controls separate the ingredients: generic measurement tools bring no detectable gain, the review removes the errors, and the evidence saves a quarter of the run time of an agent that reviews on its own. What such an agent lacks at junctions is neither skill nor tools, but a pointer to where its feedback is blind.
