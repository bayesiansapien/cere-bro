---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.34004
url: https://huggingface.co/papers/2612.34004
arxiv_url: https://arxiv.org/abs/2612.34004
date: 2026-12-24
---

# EmbodiGrade: Benchmarking Embodied Generalization from Lab Skills to Real-World Works

Scalable pretraining and self-improvement of foundation models are promising approaches to embodied generalization, but current benchmarks rely on abundant task-specific fine-tuning that may mask or even harm generalization. In this work, we decompose embodied generalization into 10 controlled dimensions and introduce EmbodiGrade with three evaluation tracks for few-shot, zero-shot, and in-context learning (ICL). EmbodiGrade includes 568 laboratory tasks (EmbodiGrade-Lab) and 50 real-world work tasks (EmbodiGrade-Real), 95 of them demonstrated, spanning 45 actions over 416 objects, derived from real human activities to help embodied intelligence transfer from the laboratory to the real-world works. In the few-shot track, we fine-tune models on 10 human demonstrations for each of 95 tasks. The zero-shot track provides no demonstrations. In the ICL track, the model observes one human or robot demonstration at test time without updating its parameters. Beyond success rate, EmbodiGrade measures safety score, execution quality, latency, and Inertia-Weighted Displacement Error (IWDE), an open-loop metric that matches closed-loop model rankings with a Pearson correlation of above 0.90 on both simulation and real-robot datasets. Evaluating 21 models in controlled generalization settings, EmbodiGrade-Lab identifies new object positions and actions as the most challenging dimensions, whereas background, camera, and embodiment perturbations are handled comparatively well. EmbodiGrade-Real shows that real-world tasks remain demanding for VLM agents in terms of completion, safety and efficiency. Further, we verify the validity of human-data scaling, whose gains come from visual supervision together with data curation to enlarge the data pool from lower-quality data.
