# FuzzyOR-Bench-EN

FuzzyOR-Bench-EN is the English-only complete reference dataset for fuzzy mathematical-programming model evaluation. It contains 150 natural-language optimization problems and the reviewed reference material needed to evaluate structure identification, deterministic model compilation, solver-code generation, and solution quality.

Each record retains its standard reference model, executable reference code, fuzzy annotations, alpha-grid results, answer fields, and provenance metadata. The dataset is a benchmark with reference models and answers; it is not a train/validation/test split.

## Files

- `dataset.json`: complete English dataset, including all 150 instances and their reference fields.
- `dataset.schema.json`: JSON Schema for `dataset.json`.
- `benchmark_convention.json`: dataset-wide modeling and scoring conventions.
- `LICENSE`: license for original release material and tools, with third-party conditions preserved.
- `THIRD_PARTY_NOTICES.md`: source, attribution, and upstream-license notes.
- `CITATION.cff`: citation metadata for this dataset release.
- `RELEASE_MANIFEST.json`: package inventory, checksums, and release metadata.

## Record contents

Each instance contains an identifier, English question, fuzzy ground-truth annotations, fuzzy coefficient annotations, a standard reference model, reference solver code, alpha-grid answer and status fields, and record metadata. The common alpha grid is `[0.2, 0.4, 0.6, 0.8, 1.0]`.

The standard reference material is included as dataset content. Independent project code, baseline runners, experiment files, maintenance scripts, and extended method notes are outside this dataset-only package.

## Interpretation and use

The reference model is an author-reviewed interpretation of each natural-language problem. Numerical validation establishes consistency of the stored model, code, and answer fields; it does not imply that the wording has only one possible mathematical interpretation or that the parameters are calibrated real-world measurements. Any feasible optimum satisfying the stated objective and constraints is acceptable when multiple optima exist.

## License and citation

Read `LICENSE` and `THIRD_PARTY_NOTICES.md` before redistribution or commercial use. Cite the release using `CITATION.cff` and acknowledge the listed upstream sources where applicable.
## GitHub storage

The large dataset.json file is stored with Git LFS. Install Git LFS before cloning or downloading the repository through Git.
