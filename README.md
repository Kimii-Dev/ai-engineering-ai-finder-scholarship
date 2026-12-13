# Scholarship Information Assistant ('AI-Finder-Scholarship')

> Answers student questions about scholarship eligibility, CGPA criteria, income thresholds and application deadlines, strictly grounded in official financial aid PDF documents.

## Problem Statement
Students struggle to navigate complex, fragmented scholarship handbooks to find financial aid they qualify for. 'AI-Finder-Scholarship' provides instant, document-grounded eligibility answers and application guidance 24/7.

## Evidence of the Problem
- Financial aid guidelines and eligibility terms are distributed across multiple official PDFs and government portals (Ministry of Higher Education Malaysia).

## Initial Related Work / Existing Approaches
- Human assistance with financial aid - context-aware, but constrained by limited operating times and overload of staff during busy times.
- Website FAQ pages and PDF guides - accurate and reliable, but piecemeal and hard to find using personal criteria.
- Generic AI assistants - versatile and context-aware, but unconnected to the official financial documents and prone to hallucinating.

## Engineering Gap / Limitation
Existing solutions lack natural-language query matching against exact policy clauses with verifiable citations, forcing students to manually filter dense financial PDFs.

## Project Objectives
- O1: Develop an AI-based scholarship advising solution based on document knowledge.
- O2: Implement the retrieval pipeline with safety guardrails and source citation techniques.
- O3: Assess answer quality, eligibility correctness, latency and safety from hallucinations of policies.

## Target Users
Undergraduate and prospective university students searching for scholarships, bursaries and financial aid options.

## Data Sources
- University Undergraduate Scholarships and Financial Assistance Guide PDF
- Guidelines for the Institutional Foundation Endowment Bursary PDF

## Weekly Progress
| Week | Focus | Deliverable | Status |
| :--- | :--- | :--- | :---: |
| W1 | System map + project scope | `README.md` + `docs/week1_*.md` | ✅ |
| W2 | Architecture + requirements + evaluation criteria | `docs/week2_*.md` + `docs/week2_architecture_v1.png` | ✅ |
| W3 | Data inventory + dual ETL pipeline + manifests | `docs/week3_*.md` + `data/pipeline_v1/` + `data/week3_manifest.json` | ✅ |
| W4 | Data quality & bias audit report | `docs/week4_data_quality_report.md` | ✅ |
| W5 | Model selection, private evaluation & MSDR | `notebooks/week5_model_selection.ipynb` + `docs/week5_model_selection_decision_record.md` + `evaluation/` | ✅ |

## Data Quality & Bias Audit
- **Report:** `docs/week4_data_quality_report.md`
- **Audited Outputs:** `data/pipeline_v1/documents/prepared_text.jsonl` (`pipeline_manifest.json`) and `data/pipeline_v1/tabular/prepared_table.csv` (`pipeline_manifest.json`)
- **Quality-Gate Decision:** `GO WITH CONDITIONS`
- **Condition Resolution (Completed Before W5 Evaluation):**
  1. Replaced FPDF latin-1 rendering with UTF-8 so `>=` and `<=` operators and `source_url` links are preserved (V1), and populated page numbers in `prepared_text.jsonl`.
  2. Fixed the truncated `bentuk_penajaan` string on JKPJ (`Pinjaman Boleh Ubah (PBU)`) in `prepared_table.csv` (V2) and updated manifest SHA-256 hashes.

## Model Selection & Empirical Evaluation
- **Selected Model:** `Qwen/Qwen2.5-1.5B-Instruct` (local Route B open-weight synthesis paired with local TF-IDF and Truncated SVD retrieval)
- **Decision Record:** `docs/week5_model_selection_decision_record.md`
- **Evaluation Notebook:** `notebooks/week5_model_selection.ipynb`
- **Exported Artifacts (`evaluation/`):**
  - `evaluation/week5_private_eval.json` (10 requirement-mapped test items across `FR1`, `FR2`, `RAI2`, `RAI4`)
  - `evaluation/week5_run_config.json` (Gate status, candidate runtime configuration, and eligibility evidence)
  - `evaluation/week5_evaluation_results.csv` (20 scored inference runs with failure taxonomy labels)
  - `evaluation/week5_summary.json` (Aggregated quality, latency, and coverage metrics)
- **Empirical Benchmark Summary:**
  - **`Qwen/Qwen2.5-1.5B-Instruct` (Selected):** **0.90 (9/10)** `scored_quality`, **17.30s** median CPU latency, 0 runtime errors. Selected for superior grounded faithfulness and reliable abstention on knowledge-gap/safety items (`E07`–`E10`), paired with prompt grounding and structured table fallback mitigations for its single `E01` fabrication.
  - **`HuggingFaceTB/SmolLM2-1.7B-Instruct` (Rejected):** **0.60 (6/10)** `scored_quality`, **13.67s** median CPU latency, 0 runtime errors. Rejected due to false abstentions (`E02`, `E04`), unsupported hedging (`E08`), and jurisdiction hallucination (`E09`).