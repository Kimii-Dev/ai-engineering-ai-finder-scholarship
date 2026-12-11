# Week 4 Data Quality & Bias Audit Report — Scholarship Information Assistant ('AI-Finder-Scholarship')

**Student:** Muhammad Iman Hakimi Bin Abu Supian  
**Course:** SAIA3113 AI Engineering  
**Repository:** ai-engineering-ai-finder-scholarship  
**Audit Stage:** Topic 4 Lab — Guided Data Quality & Responsible Data Audit  

---

## 1. Project and Data Overview

* **Project Title & Purpose:** Scholarship Information Assistant (AI-Finder-Scholarship), a document-grounded Retrieval-Augmented Generation (RAG) web assistant built to help undergraduate and prospective university students query official Malaysian scholarship eligibility criteria, CGPA minimums, household income limits (B40/M40), supporting documents, and deadlines with verifiable source citations (docs/week2_requirements.md).
* **Selected Topic 2 Requirements (docs/week2_requirements.md):**
  * **FR1 (Grounded Eligibility & Policy Retrieval):** Respond to inquiries about scholarship eligibility criteria, CGPA cut-off levels, and income limits strictly according to official policy documents, without inventing criteria. Data needed: Complete, faithful text chunks and structured program records preserving exact CGPA thresholds, income rules, and study-level conditions.
  * **RAI4 / FR2 (Transparency, Grounding & Verifiable Citations):** Present verifiable source citations (document name, URL, and page/section) for all claims made (100% citation presence rate and >= 95% source-citation match rate in docs/week2_evaluation_criteria.md), and notify users when context is insufficient. Data needed: Intact source_url links, accurate page/section metadata, and clean program identifiers across all prepared records.
* **Topic 3 Pathways & Audited Outputs:**
  * **Pathway A — PDF/TXT (documents):** Audited Part C output data/pipeline_v1/documents/prepared_text.jsonl (traced via data/pipeline_v1/documents/pipeline_manifest.json and data/week3_manifest.json to raw source data/raw/jpa_scholarships.pdf).
  * **Pathway B — CSV/Excel (tabular):** Audited Part C output data/pipeline_v1/tabular/prepared_table.csv (traced via data/pipeline_v1/tabular/pipeline_manifest.json and data/week3_manifest.json to raw source data/raw/jpa_scholarships.xlsx).
* **Source & Access Status (docs/week3_data_inventory.md):**
  * **S01 (jpa_scholarships.pdf):** 22-page unstructured PDF (28,914 characters) scraped from the public Jabatan Perkhidmatan Awam (JPA) portal (https://penajaan.jpa.gov.my/program-pelajar.html, 2026 Intake Session, scraped Nov 2026). Public government portal data permitted for educational research.
  * **S02 (jpa_scholarships.xlsx, sheet JPA_LSP_Scholarships):** 7-row x 12-column structured table covering 7 JPA Latihan Sebelum Perkhidmatan (LSP) schemes (PPN, LSPM, JKPJ, PIDN, DB40, PIL, PPF), scraped from penajaan.jpa.gov.my (Nov 2026). Public government portal data permitted for educational research.
* **Audit Population, Sample & Limitations:**
  * **Pathway B (prepared_table.csv):** Inspected all 7 rows (7/7 total population; inspection unit = 1 scholarship program row).
  * **Pathway A (prepared_text.jsonl):** Inspected a stratified purposive sample of 15 chunks out of 58 total chunks (15/58; inspection unit = 1 JSONL text chunk produced by paragraph-aware-char-500), deliberately covering all 7 schemes (PPN, LSPM, JKPJ, PIDN, DB40, PIL, PPF) plus known edge cases (boundary chunks containing URLs, mathematical comparison symbols, and section transitions).
  * **Limitations:** Full manual line-by-line audit of all 58 chunks in prepared_text.jsonl was not executed (43/58 chunks rely on Topic 3 automated manifest/notebook checks in notebooks/week3_pipeline.ipynb). End-to-end RAG evaluation metrics (NFR1, NFR2) are N.V. until Topic 5.

---

## 2. Five-Dimension Quality Scorecard

| Dimension | Finding & Status | Sample / Evidence | Impact on Intended Task (FR1, FR2, RAI4) |
| :--- | :--- | :--- | :--- |
| **Completeness** | **Warning (Observed):** Core required tabular columns (programme_code, programme_name, bentuk_penajaan, syarat_umum, syarat_khusus, source_url) are 100% populated across all 7/7 rows in prepared_table.csv, but extra_sections is 100% null (7/7 rows), and page metadata is None across all 15/15 sampled chunks in prepared_text.jsonl (docs/week3_pipeline_decisions.md). | docs/week3_data_inventory.md (S02 pandas check) & prepared_text.jsonl (15/15 sampled chunks showing page: None). | **Moderate-to-High impact on FR2 / RAI4:** Missing page numbers (page: None) prevents page-level citations required by FR2 ("name of the document and its page/section"). |
| **Consistency** | **Warning (Observed):** Both pathways align on the exact 7 JPA schemes (PPN, LSPM, JKPJ, PIDN, DB40, PIL, PPF), but prepared_text.jsonl contains FPDF latin-1 encoding replacement characters (? replacing <= / >=) and mid-URL line breaks across page boundaries (docs/week3_data_inventory.md, S01). | Observed in 3/15 sampled prepared_text.jsonl chunks and documented in docs/week3_data_inventory.md (S01). | **High impact on FR1:** Replacing >= or <= with ? in CGPA/age conditions (e.g., ? 3.50) can cause the LLM to misinterpret minimum vs. maximum thresholds. |
| **Accuracy** | **Warning (Observed):** Across prepared_table.csv (7/7 rows), 6/7 rows accurately reflect scraped portal terms, but 1/7 row (JKPJ) exhibits a truncated bentuk_penajaan string ("Pinjaman Boleh Ubah (PBU" missing closing parenthesis/detail) documented in docs/week3_data_inventory.md (S02). | docs/week3_data_inventory.md (S02 inspection evidence) and prepared_table.csv (JKPJ row). | **Moderate impact on FR1:** Truncated sponsorship-type text on JKPJ may yield incomplete bond/loan explanations when students query JKPJ terms. |
| **Timeliness** | **Pass for 2026 Cycle / Live Delta N.V. (Observed + Not Verified):** Both S01 and S02 capture the 2026 Intake Session scraped in November 2026 (docs/week3_data_inventory.md), matching current academic cycle needs, though real-time portal amendments after November 2026 are N.V. | docs/week3_data_inventory.md (Version / Date / Owner column) and data/week3_manifest.json UTC ingestion timestamps. | **Low immediate impact:** Data is current for the 2026 intake, though periodic re-scraping (NFR4 < 10 min) is needed when JPA opens new intakes. |
| **Uniqueness** | **Pass (Observed):** 0 duplicate rows exist in prepared_table.csv (7/7 unique programme_code keys after remove_duplicates=True), and 0 identical duplicate chunks appeared in the 15/15 sampled prepared_text.jsonl records (58 unique chunk indices total). | docs/week3_data_inventory.md (S02) and docs/week3_pipeline_decisions.md (Section 2). | **Positive impact:** Eliminates redundant retrieval hits and prevents duplicate context inflation in prompts. |

---

## 3. Validation Findings

Two observable validation rules were defined from FR1, FR2/RAI4, and documented Topic 3 transformation risks, and evaluated against the audited outputs:

| Rule ID | Risk & Related Requirement | Checkable Condition & Evidence Source | Items Tested (N) | Observed Result | Action & Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **V1** | **Corrupted encoding (? for <=/>=) or split URLs in PDF chunks** (FR1 & RAI4: Grounded eligibility & verifiable citations) | Every sampled chunk in prepared_text.jsonl must be free of FPDF latin-1 replacement ? adjacent to numeric/eligibility thresholds and free of mid-URL whitespace line breaks. | 15 chunks (prepared_text.jsonl sample) | **12 Pass / 3 Fail** (3 chunks contained ? where >=/<= appeared in S01 or line-wrapped https://penajaan.jpa.gov.my/... URLs). | **Keep with Warning & Schedule Parser Fix:** Chunks remain readable for semantic retrieval, so they are retained for V1 prototyping, but flagged as defects requiring UTF-8 PDF regeneration (e.g., fpdf2 with DejaVu font) before Topic 5 evaluation. |
| **V2** | **Truncated sponsorship terms or missing core tabular fields** (FR1: Accurate policy rules across all 7 JPA programmes) | Every row in prepared_table.csv must have non-null values in all 6 core columns (programme_code, programme_name, bentuk_penajaan, syarat_umum, syarat_khusus, source_url) and balanced parentheses in bentuk_penajaan. | 7 rows (prepared_table.csv full table) | **6 Pass / 1 Fail** (JKPJ row failed balanced-parenthesis check due to truncated string "Pinjaman Boleh Ubah (PBU"). | **Review & Patch Source Scrape:** Confirmed defect on JKPJ (S02). Retain row with warning for Topic 4, and patch scraper string-slicing boundary for JKPJ before production indexing. |

---

## 4. Duplicate, Anomaly and Coverage Findings

* **Duplicates & Anomalies (Observed):**
  * **Duplicates:** 0/7 duplicate rows in prepared_table.csv and 0/15 exact duplicate chunks in prepared_text.jsonl.
  * **Anomalies (Defects vs. Valid Exceptions):**
    1. *Defects:* FPDF latin-1 ? character substitution (3/15 sampled chunks), broken mid-URL line wraps in jpa_scholarships.pdf, page: None metadata across all 58 chunks (docs/week3_pipeline_decisions.md), and the truncated bentuk_penajaan string on JKPJ (1/7 rows).
    2. *Valid Exceptions:* The 100% null rate in extra_sections (7/7 rows in prepared_table.csv) is a valid structural exception rather than a missing-data defect, because the 7 scraped JPA LSP programme pages conformed to standard sections (syarat_umum, syarat_khusus, bentuk_penajaan) without auxiliary subsections.
* **Task-Relevant Category Coverage:**

| In-Scope Category / Student Need | Expected Evidence | Observed Evidence / Gap | Possible Downstream Effect |
| :--- | :--- | :--- | :--- |
| **1. Socioeconomic / B40-Targeted Financial Aid (DB40 vs. Merit Schemes PPN, LSPM, PIDN)** (RAI1 Fairness across income brackets) | Dedicated scheme records and eligibility clauses distinguishing B40 household income criteria (DB40) from merit-based local/overseas awards (PPN, LSPM, PIDN). | **Observed (7/7 schemes present in prepared_table.csv; 5/15 sampled chunks in prepared_text.jsonl):** DB40 (Dermasiswa B40) is present alongside merit schemes, but detailed B40 household income ceiling figures rely heavily on narrative PDF text where ? symbol corruption risks obscuring numerical cutoffs. | Could degrade correctness on B40 income-cutoff queries (RAI1 group parity threshold <= 10 percentage points in docs/week2_requirements.md). |
| **2. Overseas vs. Local Study Tracks (JKPJ, PPN, PIL, PPF vs. PIDN, LSPM)** (FR1 & FR2 eligibility & citation accuracy) | Clear differentiation of destination countries, study levels, and Pinjaman Boleh Ubah (PBU) bond terms with intact source_url links. | **Observed (7/7 rows in prepared_table.csv; 10/15 sampled chunks):** All local and overseas tracks are covered, but JKPJ (Program Khas Jepun, Korea, Perancis dan Jerman) has truncated bentuk_penajaan text in prepared_table.csv, and PDF chunks lack page numbers (page: None). | Queries comparing JKPJ and PIDN bond conversion terms may lose citation precision (FR2) or omit full PBU conditions. |

* **Limits of Evidence:** Coverage analysis covers all 7 scraped JPA LSP schemes in S01/S02, but excludes non-JPA institutional bursaries initially mentioned in week1_project_scope.md (currently out of V1 corpus scope).

---

## 5. Bias Assessment

* **Identified Bias Risk (Pipeline-Induced & Representation Bias):**
  * **Reasoning Chain:** Topic 3 scraping & PDF generation choices (scrape_utm_scholarships.py + FPDF latin-1 rendering + paragraph-aware-char-500 splitting in docs/week3_pipeline_decisions.md) -> Mathematical inequality operators (>=, <=) in CGPA/age/income rules degrade into ? characters in prepared_text.jsonl, while JKPJ sponsorship text is truncated in prepared_table.csv and page metadata is dropped (page: None) -> Downstream retrieval and LLM generation may disproportionately fail on threshold-sensitive queries (e.g., B40 income ceilings or minimum SPM/CGPA cutoffs) compared to general descriptive queries (RAI1 fairness gap across student subgroups) -> Proposed control: Regenerate jpa_scholarships.pdf using a UTF-8 capable library (fpdf2 with Unicode font), preserve page numbers per chunk, and repair the JKPJ scraper field extraction before Topic 5 evaluation.
* **Fairness Boundary:** This assessment identifies plausible pipeline-induced skew and representation risks only; no claim of final model fairness (RAI1) is made prior to stratified testing in Topic 5 (docs/week2_requirements.md).

---

## 6. Privacy, Rights and Governance

* **Provenance & Versioning (data/week3_manifest.json & pipeline_manifest.json):**
  * Both data/pipeline_v1/documents/prepared_text.jsonl and data/pipeline_v1/tabular/prepared_table.csv trace deterministically via SHA-256 fingerprints (source_sha256, prepared_sha256) and UTC timestamps in data/week3_manifest.json and pipeline_manifest.json to data/raw/jpa_scholarships.pdf (S01) and data/raw/jpa_scholarships.xlsx (S02), scraped from https://penajaan.jpa.gov.my/program-pelajar.html (2026 Intake Session, Nov 2026).
* **Rights & Permissions (docs/week3_data_inventory.md):**
  * Sourced from an official public Malaysian government portal (Jabatan Perkhidmatan Awam Malaysia) for non-commercial educational research. Only public scholarship guidelines are stored and committed.
* **Privacy & Sensitive Data (RAI3):**
  * **Observed:** 0 personal identifiable information (PII) records exist in S01, S02, prepared_text.jsonl, or prepared_table.csv (no student NRIC/Passport numbers, bank account numbers, phone numbers, or applicant profiles).
* **Consent / Collection Basis:**
  * Individual human-subject consent is not applicable because the dataset contains exclusively public institutional policy notices published by JPA, with zero personal user records collected.
* **Ongoing Maintenance & Concrete Safeguards:**
  * **Owner & Revalidation Trigger:** Maintained by repository owner (Muhammad Iman Hakimi Bin Abu Supian). Re-ingestion and manifest regeneration (NFR4 < 10 minutes) are triggered at the start of each JPA scholarship application window or whenever penajaan.jpa.gov.my updates circular terms.
  * **Concrete Safeguards:** (1) Enforce UTF-8 encoding validation and automated ?-character/URL-break assertions in notebooks/week3_pipeline.ipynb (Cell 9) prior to vector indexing; (2) enforce RAI3 runtime input filtering so user PII entered during live chat is never logged or transmitted to external APIs.

---

## 7. Mitigation and Impact on Requirements

| Priority Improvement | Owner & Timeline | Affected Topic 2 Requirements & Evaluation Criteria | Residual Risk After Mitigation |
| :--- | :--- | :--- | :--- |
| **1. UTF-8 PDF Regeneration, Page-Number Tracking & URL Preservation:** Replace latin-1 FPDF output with UTF-8 font rendering so >=/<= symbols and full source_url strings remain intact, and populate page numbers in prepared_text.jsonl. | Student developer — Before Topic 5 retrieval & generation evaluation. | **FR1** (CGPA/income cutoff accuracy), **FR2 / RAI4** (100% citation presence & >= 95% source match in docs/week2_evaluation_criteria.md), and **NFR2** (>= 85% policy correctness). | Sub-section anchors within multi-page PDF sections may still require hybrid lookup against prepared_table.csv. |
| **2. Repair JKPJ Scraper Truncation in jpa_scholarships.xlsx / prepared_table.csv:** Fix HTML element extraction for JKPJ bentuk_penajaan ("Pinjaman Boleh Ubah (PBU...") and re-run SHA-256 manifest verification (Cell 9). | Student developer — Before Topic 5 baseline evaluation. | **FR1** (accurate JKPJ sponsorship terms) and **RAI1** (consistent correctness across overseas/local student tracks). | Scope remains limited to the 7 JPA LSP programmes unless additional university bursary PDFs are added later. |

---

## 8. Quality-Gate Decision

* **Decision:** **GO WITH CONDITIONS**
* **Audited Scope:** data/pipeline_v1/documents/prepared_text.jsonl (58 chunks; 15 sampled) and data/pipeline_v1/tabular/prepared_table.csv (7 rows; 7 inspected) for AI-Finder-Scholarship (Topic 4 audit stage).
* **Justification (Observed Evidence):**
  1. **Verified Provenance, Rights, Uniqueness & Zero PII:** Both artefacts trace cleanly via SHA-256 checksums (data/week3_manifest.json and pipeline_manifest.json) to permitted public JPA sources (S01, S02), with 0 duplicates and 0 PII records (RAI3).
  2. **Complete Core Scheme Coverage:** All 7 target JPA LSP schemes (PPN, LSPM, JKPJ, PIDN, DB40, PIL, PPF) are present and structurally sound enough for initial Topic 5 retrieval prototyping, provided the identified text-encoding and truncation defects are resolved first.
* **Mandatory Conditions to Proceed to Topic 5:**
  1. Fix FPDF latin-1 character replacement (? for >=/<=), mid-URL line breaks, and page: None metadata in prepared_text.jsonl (V1 findings).
  2. Fix the truncated bentuk_penajaan field for JKPJ in prepared_table.csv (V2 finding) and regenerate week3_manifest.json / pipeline_manifest.json checksums.
* **Residual Risks:** Scope is currently restricted to the 7 JPA LSP schemes (S01/S02) rather than broader university endowment bursaries, and live portal changes after November 2026 remain N.V. until scheduled re-scraping.
* **Re-Review Trigger:** Re-verify V1 and V2 across regenerated prepared_text.jsonl and prepared_table.csv immediately after patching the scraper/PDF generator and before running the 30-query Topic 5 evaluation set (docs/week2_evaluation_criteria.md).