# FuzzyOR-Bench

FuzzyOR-Bench is a bilingual reference dataset for evaluating fuzzy mathematical-programming modeling. The release contains 150 aligned English and Chinese problem records. Each language is provided as its own complete dataset file.

## Dataset files

- English dataset. [data/en/dataset.json](data/en/dataset.json)
- Chinese dataset. [data/zh/dataset.json](data/zh/dataset.json)

Both files contain the same 150 identifiers, from `prob_000` through `prob_149`, and use the shared schema at the repository root. Each language is a single benchmark collection.

Each record includes the natural-language question, fuzzy ground-truth annotations, fuzzy coefficient annotations, a standard reference model, reference solver code, alpha-grid answers, verification status, and provenance metadata.

## Supporting files

- `dataset.schema.json` defines the shared JSON Schema for both language files.
- `benchmark_convention.json` defines the modeling and scoring conventions used by the reference records.
- `RELEASE_MANIFEST.json` lists the published files, record counts, and SHA-256 checksums.
- `CITATION.cff`, `LICENSE`, and `THIRD_PARTY_NOTICES.md` provide citation and redistribution information.

## Evaluation use

Use only the `question` field when constructing a public model input. The reference model, reference code, fuzzy annotations, answers, and verification fields are gold data for scoring and must remain hidden from the evaluated model. The common alpha grid is `[0.2, 0.4, 0.6, 0.8, 1.0]`.

The reference model is an author-reviewed interpretation of the problem. Its parameters describe the benchmark scenario. When several feasible solutions attain the same optimum, any of them is acceptable.

## License and citation

Read `LICENSE` and `THIRD_PARTY_NOTICES.md` before redistribution or commercial use. Cite this release using `CITATION.cff` and acknowledge the listed upstream sources where applicable.

The large JSON files are stored with Git LFS. Install Git LFS before cloning or downloading the repository through Git.
