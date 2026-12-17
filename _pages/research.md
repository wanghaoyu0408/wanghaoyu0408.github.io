---
layout: page
permalink: /research/
title: Research
description:
nav: true
nav_order: 6
---

Language models are increasingly asked to work with knowledge that is specialized, private, or changing, and to produce outputs whose quality cannot be checked against a single correct answer. The strongest systems meet these demands with models, compute, and data that most universities, hospitals, and small companies cannot afford. My research in natural language processing, data mining, and machine learning works toward one goal: **language models that remain reliable when compute and data are limited**. It follows three lines.

**Updating what a model knows.** When a model's knowledge is stale or wrong, how can we edit or adapt it precisely without retraining? Our work controls where an update goes, how it is trained, and what form it takes, so that an edit does not spill over to unrelated knowledge and the model can reason with the new fact.

- RoseLoRA (EMNLP'24): row- and column-wise sparse low-rank updates for knowledge editing and fine-tuning.
- BaFT (ICLR'25): basis-level representation fine-tuning for scalable and continual editing.
- OverTone (ICML'25): token-level smoothing that mitigates heterogeneous token overfitting in editing.
- PEANuT (KDD'26): weight-aware neural tweakers that take adaptation beyond linear updates.

**Grounding answers in evidence.** How can a small model search for evidence and reason over it when retrieval is noisy and questions need several hops? We work on cleaner retrieval, robust training, multi-hop planning, and evaluation in the wild.

- BlendFilter (EMNLP'24): query generation blending and knowledge filtering.
- RoseRAG (ACL'25 Findings) and RIMS (COLM'26): preference optimization that makes small models robust to noisy retrieval.
- Collab-RAG (COLM'25) and AceSearcher (NeurIPS'25 Spotlight): training small models to decompose and solve multi-hop questions.
- KAMR (COLM'26): knowledge-aligned multi-hop retrieval over knowledge graphs.
- RAG in the Wild (ACL'26 Findings): evaluating retrieval on a datastore that mixes many knowledge sources.

**Checking answer quality.** When a task has no single correct answer, how can we tell whether the model did well and turn that judgment into a training signal? We turn task requirements into explicit, checkable rubrics and use them as rewards.

- OpenRubrics (ACL'26): scalable synthetic rubric generation for reward modeling and LLM alignment.
- Rubric-ARM (ICML'26): alternating reinforcement learning of the rubric generator and the judge.
- RUBRIC-ARROW (arXiv'26) and ReVeR (arXiv'26): pointwise rubric rewards, with tool-augmented judges that ground verdicts in evidence.
- SPIRE (ECCV'26): learning a user's unstated design intent for agentic slide generation.

**Foundations and broader contributions.** The efficiency focus above grows out of my Ph.D. work on compact representations and adaptive inference, including LightToken (KDD'23), HadSkip (EMNLP'23 Findings), and LightLT (ICDE'24). I have also worked on model fairness, where SimFair received the AAAI'23 Distinguished Paper Award, and on federated learning for multilingual models and RLHF.

**Looking ahead.** I plan to combine the three lines into small models that can be updated, grounded in evidence, and checked: models that decide when to answer from their own knowledge, when to retrieve, and when to edit; rubric rewards for long-horizon agents; and reliable AI for scientific problems.

See the [publications](/publications/) page for the full list of papers.
