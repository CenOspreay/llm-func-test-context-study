# ISSTA 2027 Anonymous Replication Package

> **Double-Blind Notice:** All author names, local machine paths, usernames, institutional domains, and API organization IDs have been removed. All 2,130 JSON files pass strict `json.loads` validation.

## Quick Verification Map: Paper Tables 4–12 → Scripts & Output Files

| Paper Table / Analysis | Primary Script(s) | Exact Data / Output File(s) |
|---|---|---|
| **Table 1** (20 Tasks, Merge Dates, LOC, Intents) | `per_pr_metadata_20tasks.csv` | `per_pr_metadata_20tasks.csv`, `01_protocol_and_frozen_inputs/work/rq_all/inference/tasks.csv` |
| **Tables 4–5** (RQ1: 251 Probes × 4 Conditions) | `01_protocol_and_frozen_inputs/work/rq_all/rq1_stats.py`, `06_analysis_and_execution_scripts/work/rq_all/wave2_rq1.py` | `01_protocol_and_frozen_inputs/work/rq_all/rq1/summary.json`, `01_protocol_and_frozen_inputs/work/rq_all/sample/rq1_analysis/verified.json`, `05_rq1_expansion_32_files/work/rq_all/sample/wave2/rq1_analysis/verified.json` |
| **Tables 6–7** (RQ2: 20-Task Means & Holm Exact Wilcoxon) | `01_protocol_and_frozen_inputs/work/final_data/analyse.py`, `01_protocol_and_frozen_inputs/work/final_data/metrics.py` | `01_protocol_and_frozen_inputs/work/rq_all/inference/primary_r1_group_stats.csv`, `01_protocol_and_frozen_inputs/work/rq_all/inference/primary_r1_effects.csv`, `03_blind_reviews_ai/blind_reviews_all/round1_475_blind_reviews.csv` |
| **Table 8** (475/475 Round-1 CM-DB vs. SM Asymmetry) | `03_blind_reviews_ai/blind_reviews_all/round1_475_blind_reviews.csv` | `03_blind_reviews_ai/blind_reviews_all/round1_475_blind_reviews.csv` |
| **Table 9** (160-Case Round-2 AI & Dual-Human H1/H2 Audit) | `03_blind_reviews_ai/blind_reviews_all/round2_160_stratified_audit.csv` | `03_blind_reviews_ai/blind_reviews_all/round2_160_stratified_audit.csv`, `04_dual_human_validation/` |
| **Table 10** (Core-6 Cross-Model GPT & Cross-Vendor Gemini) | `02_generation_and_cross_model/work/rq_all/cross_model_gen/gpt-5.6-sol/verified_summary.json` | `02_generation_and_cross_model/work/rq_all/cross_model_gen/gpt-5.6-sol/*/verified_summary.json`, `03_blind_reviews_ai/blind_reviews_all/202_blind_reviews.csv`, `03_blind_reviews_ai/blind_reviews_all/raw_json/202_summary.json` |
| **Table 11** (Per-Project Breakdown & Leave-One-Out) | `01_protocol_and_frozen_inputs/work/rq_all/inference/case_judgments.csv` | `03_blind_reviews_ai/blind_reviews_all/round1_475_blind_reviews.csv` |
| **Table 12** (RQ4: 321 Cases, 67 Passing, 41 Mutants, Eq-Budget) | `01_protocol_and_frozen_inputs/work/rq_all/rq4/` | `01_protocol_and_frozen_inputs/work/rq_all/rq4/group_summary.json`, `01_protocol_and_frozen_inputs/work/rq_all/rq4/r1/summary.json`, `01_protocol_and_frozen_inputs/work/rq_all/rq4/extended/summary.json` |

---

# Anonymous Replication Package (ISSTA 2027)

**Paper Title:** *How Code Changes and Documentation Affect Scenario Discovery and Oracle Justification in LLM-Based Functional Test Generation*

This repository contains the complete anonymized replication package for our paired $2\times 2$ factorial empirical study across 20 real functional changes from ERPNext, Saleor, and Zulip (475 first-run test cases, 251 reference intents), plus the separate pretix #5766 historical regression check.

## Directory Structure

- `01_protocol_and_frozen_inputs/`
  - `ISSTA_Research_Protocol.md`: Frozen study protocol, rubric definitions, and cohort specifications.
  - `work/`: Frozen input packets ($R$, $C$, $K$) with BM25 retrieval provenance, generation prompts and strict six-field JSON schemas, deduplicated reference intents, primary 20-task same-model results (`gpt-6.2-sol`), and RQ4 component execution/mutation harnesses.
- `02_generation_and_cross_model/`
  - `matrix.json` and `work/rq_all/expanded_results.json`: Complete 20-task summary results and cross-model matrices.
  - `work/rq_all/sample/wave2/verified.json`: Verified Wave-2 expansion records.
  - `work/rq_all/cross_model_gen/gpt-5.6-sol/`: Core-6 cross-model generation outputs (213 cases), blind keys, judgments, exact $O(n^3)$ DP Wilcoxon script (`dp.py`), and matrix aggregation scripts (`matrix.py`, `report.py`).
- `03_blind_reviews_ai/`
  - `blind_reviews_all/`: Complete 475-case Round-1 dual-blind cross-family AI reviews (`Gemini 4 Neon`), 160-case Round-2 sharpened-rubric dual-blind AI reviews, and Core-6 cross-vendor `Gemini 4 Neon` (202 cases) blind reviews (CSV + raw JSON + arbitrated outputs).
  - `blind_review_160/`: Stratified 160-case sampling plan (`seed=20261219`, 40 per condition $G1$--$G4$, proportional across projects) and adjudication records.
- `04_human_blind_validation_160/`
  - `human_review_160_H1.xlsx` and `human_review_160_H2.xlsx`: Complete independent dual-human blind annotations on the stratified 160-case packet (with condition labels and AI verdicts stripped).
  - `score_human_audit.py`: Scoring script computing H1--H2 inter-rater reliability (Cohen's $\kappa$), conservative label aggregation (`H-Arb`), Horvitz--Thompson weighted proportions, and paired task-level effects.
- `05_rq1_expansion_32_files/`
  - All 32 citation-verified Wave-2 RQ1 expansion evidence-coding files (`work/rq_all/sample/wave2/rq1_analysis/rq1/`) and blind-review reconciliation outputs.
- `06_analysis_and_execution_scripts/`
  - Additional inference, paired-effect, and RQ1/RQ2 comparison scripts (`runner.py`, `analyze.py`, `wave2_rq1.py`, `compare_human_model.py`).

## Deterministic Seeds & Reproducibility

- Primary generation job ordering: `73123`
- Round-1 dual-blind AI review shuffle: `2145 + ord(role)`
- Stratified 160-case sampling (Round-2 AI & Dual-Human): `20261219`
- Additional fixed analysis seeds: `361`, `20261211`

## Source Licenses

All underlying project artifacts originate strictly from public open-source repositories under their respective licenses:
- **ERPNext**: GPL-3.0
- **Saleor & Saleor Docs**: BSD-3-Clause
- **Zulip**: Apache-2.0
- **pretix**: AGPL-3.0 (with additional terms)

No private user data or personally identifiable information (PII) is included.
