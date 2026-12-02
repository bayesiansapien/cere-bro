---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.652239+00:00
arxiv_id: 2611.39434
url: https://huggingface.co/papers/2611.39434
arxiv_url: https://arxiv.org/abs/2611.39434
date: 2026-12-01
---

# SE-JEPA: Self-Evolving Latent World Models

We propose SE-JEPA, a framework that turns deployment experience into reusable predictive knowledge, enabling world models to learn continually under recurring environmental changes. The method decouples fast within-episode adaptation from cross-episode learning, building predictive capabilities by replaying observed interaction trajectories rather than directly inheriting episode-specific weight updates. SE-JEPA automatically groups predictively compatible trajectories into predictive domains and trains a separate slow predictor for each domain in a fixed representation space. Prediction errors guide experience selection and predictor validation, while current interactions determine which predictor to use for planning. The framework requires neither predefined domain labels nor domain-switch signals and supports both gradient-based and sampling-based planners. Experiments show that SE-JEPA improves test success over AdaJEPA by 15.4-17.1 percentage points on unseen PushObj shapes during pretraining and 15.9-18.7 points on PushT visual shifts. In a repeated-goal stream spanning 14 shape and visual conditions, online success increases from 65.3% to 75.5% over five deployment rounds. Furthermore, with DINO-WM as the backbone, a predictor trained through a single consolidation pass reduces Chamfer distance by 47% on rope instances excluded from learning, without within-episode adaptation. These results demonstrate that SE-JEPA not only corrects current predictions but also enables world models to continually improve subsequent planning. Project Website: https://celveen.github.io/SE-JEPA-Page.
