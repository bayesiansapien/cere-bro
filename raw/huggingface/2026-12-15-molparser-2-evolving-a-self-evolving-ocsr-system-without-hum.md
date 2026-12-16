---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18167
url: https://huggingface.co/papers/2612.18167
arxiv_url: https://arxiv.org/abs/2612.18167
date: 2026-12-15
---

# MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation

The growing use of AI agents in scientific literature analysis increases the need for optical chemical structure recognition (OCSR) that reliably converts molecular diagrams into machine-readable representations. MolParser has enabled large-scale, low-cost, and accurate end-to-end recognition of chemical structures in real-world literature, while E-SMILES has broadened the range of representable molecules and Markush structures. Nevertheless, substantial challenges remain at the boundaries of both representation and recognition. Complex stereochemical configurations often require interpretation beyond local atom--bond extraction, and intricate Markush structures can exceed the expressive capacity of existing representations. These cases also make training data increasingly difficult to annotate because conventional chemical drawing tools impose representational constraints, and tracing a source diagram does not necessarily recover its intended stereochemistry. We present MolParser-2-Evolving (abbreviated as MolParser-2-Evo), a self-evolving OCSR system that jointly advances molecular representation, training data, and recognition without additional human annotation. The system uses large-scale inference over scientific literature to identify challenging cases, guiding the evolution of E-SMILES and the iterative refinement of training data and models. This coupled process expands the space of encodable structures while improving recognition within it. MolParser-2-Evo aims to reduce reliance on manual annotation and drawing-tool development while advancing OCSR for complex stereochemical and Markush structures. API usage is documented on https://github.com/dptech-corp/MolParser#commercial-api.
