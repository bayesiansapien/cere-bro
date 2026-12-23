---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.34022
url: https://huggingface.co/papers/2612.34022
arxiv_url: https://arxiv.org/abs/2612.34022
date: 2026-12-22
---

# Experience Prompting: In-context Adaptation to Object Physics in Video Models

Video generative models hold great promise as visual world models for embodied agents. However, their predictions rely largely on appearance priors from pre-training (e.g., how brittle an object looks in a static image), rather than on the agent's visual experience with the objects at hand and the physical properties it reveals. We introduce in-context adaptation to object physics, a new task in which a video model must base its predictions on observed physical behavior. Given one or more reference videos showing how objects respond to physical interactions, the model generates videos of the same objects in new scenarios consistent with the demonstrated physical properties. This prior experience may come from the same scene (e.g., collected by a robot), or may need to be generalized across environments, actions, and embodiments. To tackle this task, we propose Experience Prompting, which prompts a pre-trained video generative model with these reference videos through ControlNet branches that extract behavioral evidence from them. We construct a diverse simulation dataset spanning varying degrees of restitution, plastic deformation, and fracture, with reference-query pairs involving different interactions. Trained only on this synthetic data, our model generalizes to real-world scenarios and human-object interactions, transfers physical properties across interactions, and composes evidence from multiple references. After task-specific fine-tuning, it predicts the consequences of actions in physics-aware tasks on simulated and real robots.
