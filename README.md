# FuzzyOR-Bench

**FuzzyOR-Bench** (v1.2.0) is a bilingual (English and Chinese) benchmark for natural-language fuzzy mathematical programming. It contains **150 aligned decision problems** (`prob_000`–`prob_149`) covering fuzzy parameters, soft constraints, and fuzzy objectives, paired with structured reference models, executable reference solver scripts, and numerically verified reference solutions across five $\alpha$-cut levels (`[0.2, 0.4, 0.6, 0.8, 1.0]`).

## Benchmark Overview

| Dimension | Breakdown |
| --- | --- |
| Problems | 150 aligned bilingual instances (`prob_000`–`prob_149`) |
| Deterministic branches | **44 single-objective** parametric $\alpha$-cut (28 with independent soft constraints, 16 pure single-objective) + **106 multi-objective / soft-constraints-only** Bellman–Zadeh max-min (104 multi-objective, 2 soft-constraints-only) |
| Optimization classes | **70 LP** (continuous) and **80 MILP** (21 integer, 9 binary, 50 mixed) |
| Model scale (median / max) | Expanded scalar variables: `12 / 3,896`; hard constraints: `9.5 / 6,219`; soft requirements: `4 / 218` |
| Fuzzy features | 150 problems with soft requirements or goal aspirations; 133 include fuzzy parameters (100 objective coeff., 80 constraint coeff., 104 hard RHS) |
| Membership shapes | Triangular (105), trapezoidal (34), asymmetric piecewise-linear (21), Gaussian (6) *(multi-label)* |
| $\alpha$-cut grid | `[0.2, 0.4, 0.6, 0.8, 1.0]` (**744** verified `optimal` + **6** solver-proven `infeasible` high-$\alpha$ single-objective points: `prob_014` at $\alpha=0.8$, and `prob_005, prob_014, prob_015, prob_019, prob_061` at $\alpha=1.0$) |
| Source inspiration | IndustryOR (24), NLP4LP (25), LogiOR (20), ComplexOR (30), IndusCP (50), textbook-adapted (1) |

## Dual-Branch Deterministic Formulation (Convention v4.0.0)

Following mainstream fuzzy mathematical programming practice, FuzzyOR-Bench compiles deterministic counterparts by problem goal structure (`metadata.deterministic_branch`):

1. **Single-objective parametric $\alpha$-cut (`single_objective_alpha_cut`, 44 instances)**: After conservative $\alpha$-cut replacement of fuzzy parameters, optimize the original business objective $z(x;\alpha)$ directly in its stated direction (`max` or `min`) over hard constraints $H(\alpha)$ and enforce every independent flexible constraint as $\mu_k(x) \ge \alpha$ (no auxiliary $\lambda$ variable). At high $\alpha$ (`0.8` or `1.0`), tightening flexible-constraint cuts can yield a provably infeasible instance, recorded explicitly in `answer.statuses_by_alpha`.
2. **Multi-objective and soft-constraints-only max-min (`multi_objective_max_min`, 106 instances)**: Normalize all soft objectives and flexible requirements via piecewise-linear membership functions $\mu_k(x)\in[0,1]$ and maximize the Bellman–Zadeh common satisfaction variable $\lambda = \min_k \mu_k(x)$ over $H(\alpha)$.

## Repository Layout

All files are stored directly in standard Git (no Git LFS required; total repository download ~41 MiB).

### Lightweight Public Inputs (Question-Only)

- [`data/en/questions.jsonl`](data/en/questions.jsonl) — 150 English problem statements (`id`, `question` only; unchanged since v1.1.0)
- [`data/zh/questions.jsonl`](data/zh/questions.jsonl) — 150 Chinese problem statements (`id`, `question` only; unchanged since v1.1.0)

### Full Reference Datasets (Gzip-Compressed JSON)

- [`data/en/dataset.json.gz`](data/en/dataset.json.gz) — Complete English dataset with gold annotations, reference models (`verification_spec`), executable solver scripts, and 5-$\alpha$ answers (19.33 MiB compressed; 371.94 MiB uncompressed)
- [`data/zh/dataset.json.gz`](data/zh/dataset.json.gz) — Complete Chinese dataset with the same 150 identifiers and aligned reference answers (19.35 MiB compressed; 371.63 MiB uncompressed)

### Supporting Files

- [`dataset.schema.json`](dataset.schema.json) — Shared JSON Schema (`schema_version: 2.6`) for both language files
- [`benchmark_convention.json`](benchmark_convention.json) — Machine-readable dual-branch modeling, $\alpha$-cut conversion, and scoring conventions (`convention_version: 4.0.0`)
- [`RELEASE_MANIFEST.json`](RELEASE_MANIFEST.json) — Published file inventory, record counts, and SHA-256 checksums
- [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) — Citation, licensing, and upstream attribution notices

## Download & Quick Start

Clone directly with standard Git (or download the archive from [GitHub Releases](https://github.com/linbo618/FuzzyOR-Bench/releases)):

```bash
git clone https://github.com/linbo618/FuzzyOR-Bench.git
```

Use **only** `questions.jsonl` (or the `id` and `question` fields) as inputs to an evaluated model. All remaining fields (`fuzzy_groundtruth`, `fuzzy_coefficient_groundtruth`, `model`, `code`, `answer`, `metadata`) are gold evaluation data and must remain hidden from the model under test.

```python
import gzip
import json

# 1. Load lightweight public inputs (for model inference)
with open("data/en/questions.jsonl", encoding="utf-8") as f:
    questions = [json.loads(line) for line in f]
print(len(questions), questions[0]["id"])

# 2. Load full reference dataset directly from .json.gz (for offline evaluation)
with gzip.open("data/en/dataset.json.gz", "rt", encoding="utf-8") as f:
    bench = json.load(f)
inst = bench["instances"][3]  # prob_003: single_objective_alpha_cut
print(
    inst["id"],
    inst["metadata"]["deterministic_branch"],
    inst["answer"]["statuses_by_alpha"],
    inst["answer"]["objective_values_by_alpha"],
)

# 3. Resolve deduplicated evidence spans in fuzzy_groundtruth
spans = inst["fuzzy_groundtruth"]["text_spans"]
first_obj = inst["fuzzy_groundtruth"]["objects"][0]
print(first_obj["id"], "->", spans[first_obj["text_span_index"]][:80])
```

## Changelog

- **v1.2.0 (Schema 2.6, Convention 4.0.0)**:
  - Upgraded the **44 single-objective instances** (28 with independent soft constraints + 16 pure single-objective) in both EN and ZH datasets to the **parametric $\alpha$-cut formulation**: direct optimization of the native business objective $z(x;\alpha)$ with independent flexible constraints enforced at $\mu_k(x) \ge \alpha$ (no $\lambda$ variable).
  - Updated reference solver scripts (`code.source`), 5-$\alpha$ reference answers (`answer`: 744 verified `optimal` + 6 solver-proven `infeasible` high-$\alpha$ points), `fuzzy_groundtruth.aggregation`, `model.variables`, `model.canonical_components.objective`, and added explicit `metadata.deterministic_branch` and `metadata.primary_goal_id`.
  - Upgraded `benchmark_convention.json` to v4.0.0 and `dataset.schema.json` to Schema 2.6 to codify dual-branch modeling and branch-separated evaluation (`RFR`/`NOSR` globally; `Gap` on single-objective; `Regret`/`MFS` on multi-objective).
  - All 150 EN/ZH natural-language questions (`questions.jsonl`) and all 106 multi-objective/soft-constraints-only reference models, solver scripts, and answers remain unchanged from v1.1.0.
- **v1.1.0 (Schema 2.5)**: Deep-cleaned redundant copies, deduplicated `text_spans`, and packaged EN/ZH datasets as plain-Git `.json.gz` without Git LFS.

## License and Citation

Original authored content in this release is provided under [`LICENSE`](LICENSE) for non-commercial research, education, benchmarking, and internal evaluation. Upstream provenance and third-party terms are documented in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Please cite this release using [`CITATION.cff`](CITATION.cff) and acknowledge the relevant upstream sources.
