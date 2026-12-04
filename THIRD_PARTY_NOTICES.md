# Sources and adaptation notices

This release contains independently adapted business questions and fuzzy
reference models. It does not bundle the upstream datasets, upstream solver
implementations, retrieval knowledge bases or their original answer files.
The original material authored for this release is covered by `LICENSE` for
non-commercial research, education, benchmarking and internal evaluation.
Source associations are provenance claims, not certifications that an upstream
formulation or real business data were preserved. The table below is the complete
provenance summary included in this release.

| Source | Associated records | Source entry point | Published license information |
| --- | --- | --- | --- |
| IndustryOR | 001–003, 005–009, 014–029 (24) | [CardinalOperations/IndustryOR](https://huggingface.co/datasets/CardinalOperations/IndustryOR) | Dataset card: CC BY-NC 4.0 |
| NLP4LP | 004, 010–013, 030–049 (25) | [udell-lab/NLP4LP](https://huggingface.co/datasets/udell-lab/NLP4LP) | Dataset card: CC BY-NC 4.0; research use restriction stated by authors |
| LogiOR | 050–069 (20) | [LabMem012/LogiOR](https://huggingface.co/datasets/LabMem012/LogiOR) | Dataset card: CC BY 4.0 |
| ComplexOR | 070–099 (30) | [Chain-of-Experts](https://github.com/xzymustbexzy/Chain-of-Experts) | No dataset-wide license was established from the checked upstream repository; these records are controlled synthetic adaptations and no upstream raw files are included |
| IndusCP | 100–149 (50) | [ConstraintLLM](https://github.com/william4s/ConstraintLLM) | Repository [MIT license](https://github.com/william4s/ConstraintLLM/blob/main/LICENSE), copyright (c) 2026 constraintllm authors; individual third-party problem material is not thereby relicensed |
| Textbook-adapted | 000 (1) | Textbook-based problem (`textbook_adapted` in record metadata) | Not attributed to an upstream benchmark |

The source descriptions and license evidence above were checked on 2026-10-22.
Repository software licenses and dataset permissions are distinct. The project
license covers the original adaptations and release tooling only; it does not
relicense upstream material. Users who reuse any source-derived element must
comply with the corresponding upstream terms or obtain permission where those
terms are not established.

All 150 records are adapted or synthetic scenarios: 64 (42.67%, including 1
textbook-adapted problem and 63 benchmark-inspired adaptations) are manual
adaptations/family inspirations, and 86 (57.33%) are controlled synthetic
scenarios. None is certified as an unchanged original problem/model. These
percentages describe record relationships, not textual or constraint-edit
percentages. The modifications include business-context rewriting, new entities
and parameters, fuzzy coefficients/RHS, soft membership boundaries, max-min
aggregation and, where applicable, domain-model expansion.

## Research references

- Huang et al. *ORLM: A Customizable Framework in Training Large Models for Automated Optimization Modeling*. [arXiv:2405.17743](https://arxiv.org/abs/2405.17743).
- AhmadiTeshnizi, Gao and Udell. *OptiMUS: Scalable Optimization Modeling with (MI)LP Solvers and Large Language Models*. [arXiv:2402.10172](https://arxiv.org/abs/2402.10172).
- Yang et al. *ORThought: Benchmarking and automating logistics optimization modeling via structured LLM reasoning*. [Dataset citation](https://huggingface.co/datasets/LabMem012/LogiOR), [arXiv:2508.14410](https://arxiv.org/abs/2508.14410).
- Xiao et al. *Chain-of-Experts: When LLMs Meet Complex Operations Research Problems*. ICLR 2024. [OpenReview](https://openreview.net/forum?id=HobyL1B9CZ).
- Shi et al. *ConstraintLLM: A Neuro-Symbolic Framework for Industrial-Level Constraint Programming*. EMNLP 2025. [ACL Anthology](https://aclanthology.org/2025.emnlp-main.809/).
