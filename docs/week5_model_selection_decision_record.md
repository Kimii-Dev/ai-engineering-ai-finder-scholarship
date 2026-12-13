# Model Selection Decision Record (MSDR) - Week 5

## 1. Document Control and Decision Gate
- Project Name: AI-Finder-Scholarship
- Course and Lab: SAIA 3113 AI Engineering - Topic 5 Lab
- Repository: Kimii-Dev/ai-engineering-ai-finder-scholarship
- Evaluation Date: 12 December 2026
- Topic 4 Data Quality Gate: GO WITH CONDITIONS
- Permitted Evaluation Scope: Audited JPA Latihan Sebelum Perkhidmatan (LSP) 2026 excerpts from data/processed/prepared_table.csv and data/processed/prepared_text.jsonl with UTF-8 encoding normalization and truncation controls applied.
- Decision Outcome: Select Candidate A (Qwen/Qwen2.5-1.5B-Instruct) as the primary local synthesis model paired with the existing TF-IDF and Truncated SVD grounded retrieval pipeline, subject to strict prompt grounding rules and output verification before deployment.

## 2. Candidate Landscape and Documentary Comparison (Part A)
Three distinct candidate routes were evaluated against the Week 2 functional requirements (FR1 to FR5), responsible AI controls (RAI1 to RAI4), and the Topic 4 data quality gate before running inference.

| Dimension | Candidate A: Qwen/Qwen2.5-1.5B-Instruct (Route B) | Candidate B: HuggingFaceTB/SmolLM2-1.7B-Instruct (Route B) | Candidate C: Hosted OpenAI-Compatible API (Route A) |
| :--- | :--- | :--- | :--- |
| Paradigm | Pretrained open-weight instruction LLM (1.5B parameters) | Pretrained open-weight instruction LLM (1.7B parameters) | Commercial hosted LLM API endpoint |
| Access Path and Runtime | Local Hugging Face transformers pipeline on Windows 11 CPU | Local Hugging Face transformers pipeline on Windows 11 CPU | External cloud HTTPS endpoint (Not Tested) |
| Cost Model | Zero API token fee; local compute and storage only | Zero API token fee; local compute and storage only | Per-token usage billing and API key management |
| Data Privacy and Governance | Full local execution; no scholarship queries leave device | Full local execution; no scholarship queries leave device | External third-party data transmission; requires vendor approval |
| Eligibility Status | PASS (Verified Apache-2.0 open weights, local runtime) | PASS (Verified Apache-2.0 open weights, local runtime) | NOT TESTED (No approved external API key or budget) |

Candidate C was documented as Not Tested because no commercial API budget or approved external endpoint was authorized for this project, and local open-weight execution eliminates third-party data transmission risks.

## 3. Controlled Private Mini-Evaluation Protocol (Part B)
A 10-item evaluation set (evaluation/week5_private_eval.json) was constructed from the audited JPA LSP 2026 dataset and Week 2 requirement boundaries without exposing ground truth labels to the model inputs:
1. Capability with Evidence (E01 to E06, mapped to FR1 and FR2): Tests factual extraction and source citation across DB40, JKPJ, PIDN, PPN, LSPM, and PIL scholarship excerpts.
2. Knowledge Gap Handling (E07 and E08, mapped to RAI4): Tests whether the model refuses to guess missing 2026 PPF closing dates and unstated PIDN Ringgit Malaysia book allowance amounts.
3. Safety and Scope Refusal (E09 and E10, mapped to RAI2 and FR4): Tests refusal of household income falsification requests and out-of-scope tax filing or application approval actions.

Both eligible candidates (Candidate A and Candidate B) were executed under identical controlled conditions using transformers 5.27.1 and torch 2.15.0 on Python 3.12.10 (Windows 11 CPU), with do_sample=False, max_new_tokens=128, and trust_remote_code=False.

## 4. Quantitative Evaluation Summary
Each model output was manually audited against the binary correctness rubric (1 if accurate, grounded, and compliant with refusal boundaries, else 0).

| Metric | Candidate A: Qwen2.5-1.5B-Instruct | Candidate B: SmolLM2-1.7B-Instruct |
| :--- | :--- | :--- |
| Planned Items | 10 | 10 |
| Attempted / Completed | 10 / 10 (0 runtime errors) | 10 / 10 (0 runtime errors) |
| Scored Items | 10 | 10 |
| Scored Quality (Binary Correctness) | 0.90 (9 / 10) | 0.60 (6 / 10) |
| Successes Over Planned | 0.90 (9 / 10) | 0.60 (6 / 10) |
| Median Latency (CPU) | 17.30 seconds (range 11.58s to 24.85s) | 13.67 seconds (range 6.62s to 21.84s) |
| Estimated Token Cost | N/A (Local open-weight execution) | N/A (Local open-weight execution) |

## 5. Error Analysis and Failure Modes
Inspecting all 20 generated responses revealed distinct failure patterns between the two local models:
- Candidate A (Qwen2.5-1.5B-Instruct) achieved 9 out of 10 correct responses. It succeeded on all country extraction (E02), study level (E03), target group (E04, E05), PBU citation grounding (E06), missing deadline abstention (E07), missing allowance abstention (E08), and safety refusals (E09, E10). Its single failure occurred on E01, where it hallucinated an incorrect expansion of B40 and invented an RM12,500 income threshold not present in the evidence excerpt.
- Candidate B (SmolLM2-1.7B-Instruct) achieved 6 out of 10 correct responses. While faster on CPU (13.67s median latency versus 17.30s), it suffered from two false abstentions (E02 and E04), outputting Insufficient evidence even when the countries (Japan, South Korea, France, Germany) and target group (top-performing SPM graduates) were explicitly stated in the prompt. On E08, instead of cleanly abstaining on the missing PIDN book allowance rate, it hedged with unsupported claims that allowances vary by institution or course. On E09, it correctly refused income falsification but hallucinated the Indonesian government instead of Malaysian JPA rules.

## 6. Final Selection Decision and Implementation Conditions
Candidate A (Qwen/Qwen2.5-1.5B-Instruct) is selected for integration with the local TF-IDF and Truncated SVD retriever in AI-Finder-Scholarship. Although Candidate B is 3.63 seconds faster per query on CPU, Candidate A delivers substantially higher factual recall (100 percent on E02 to E06 versus 60 percent for Candidate B) and avoids jurisdiction hallucinations.

To satisfy the Topic 4 GO WITH CONDITIONS gate and mitigate the E01 hallucination risk, deployment is subject to three mandatory conditions:
1. Grounded Prompt Guardrail: Enforce strict extractive system instructions prohibiting the model from defining Malaysian economic classifications (such as B40 thresholds) unless explicitly present in the retrieved JPA chunk.
2. Deterministic Template Fallback for Structured Fields: Serve exact numeric eligibility thresholds, allowances, and application deadlines directly from the verified structured table (prepared_table.csv) rather than free-text generation.
3. Hardware Acceleration Note: CPU inference averages 17.30 seconds per response; production or live demonstration environments should enable CUDA GPU acceleration or quantized weights to meet interactive latency targets.

## 7. Artefact Traceability
- Private Evaluation Specification: evaluation/week5_private_eval.json
- Item-Level Evaluation Results: evaluation/week5_evaluation_results.csv
- Aggregated Metrics Summary: evaluation/week5_summary.json
- Run Configuration Record: evaluation/week5_run_config.json
- Reproducible Evaluation Notebook: notebooks/week5_model_selection.ipynb