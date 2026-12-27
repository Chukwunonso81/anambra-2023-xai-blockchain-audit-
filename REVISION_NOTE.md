# Revision Note — Anambra 2023 Polling Unit Anomaly Detection

- **Repository:** `https://github.com/Chukwunonso81/anambra-2023-xai-blockchain-audit-`
- **Branch:** `main`
- **Commit SHA:** `facce1022fce62674c4836946db4827815c996a5`
- **Submission Status:** Remediation v3 (post-cutoff submission; SHA updated to include per-row audit artifacts)

## 1. Scope Cleanup
- Scoped out non-essential blockchain and LOATO claims to align the manuscript and repository with the core TreeSHAP / Random Forest anomaly-detection audit.
- Kept the evaluation and explanation match rule aligned with the implementation in `run_experiments.py`.

## 2. Reconciled Metrics
- Hybrid F1: `0.883`
- A1 detection recall: `55.0%`
- A1 / A4 explanation match rates: `100.0%` / `98.7%`
- Cross-check all archetype counts (`N`, `D`, `M`) and detection/fidelity rates against the generated JSON/CSV before finalizing the `.docx` and `.pptx`.

## 3. Per-Row Audit Outputs
- `run_experiments.py`: Added `_extract_positive_class_shap` and `export_per_archetype_audit` and wired export at the end of `run_all_benchmarks()`.
- `outputs/remediation/per_row_test_explanations.csv`: Saved per-row test predictions, detections, match decisions, and top positive SHAP attributions.
- `outputs/remediation/archetype_explanation_audit.json`: Saved archetype summary counts, match rule, and non-null matching/non-matching test examples.


