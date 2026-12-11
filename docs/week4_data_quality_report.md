# Week 4 Data Quality & Bias Audit Report - AI-Finder-Scholarship

**Student:** Muhammad Iman Hakimi Bin Abu Supian  
**Course:** SAIA3113 AI Engineering  
**Repository:** ai-engineering-ai-finder-scholarship  

---

## 1. Project and Data Overview

* **Project Title and Purpose:** Scholarship Information Assistant (AI-Finder-Scholarship). It is a document-grounded RAG assistant that helps undergraduate and prospective students check scholarship eligibility, CGPA cutoffs, household income limits, and application deadlines using official Malaysian scholarship documents (docs/week2_requirements.md).
* **Selected Topic 2 Requirements (docs/week2_requirements.md):**
  * **FR1:** The system must answer questions on scholarship eligibility criteria, CGPA cutoffs, and income limits strictly from the policy documents without making up criteria. *Data needed:* Complete text chunks and structured table rows with intact CGPA numbers, income limits, and study conditions.
  * **RAI4 (and FR2):** The system must provide verifiable source references (document name, source portal reference, and page or section) for every claim (100% citation presence and >= 95% source match in docs/week2_evaluation_criteria.md) and notify users when context is missing. *Data needed:* Intact source_url fields, page numbers, and clear scheme names.
* **Topic 3 Pathways and Audited Outputs:**
  * **Pathway A (PDF/TXT):** Part C output data/pipeline_v1/documents/prepared_text.jsonl, traced through data/pipeline_v1/documents/pipeline_manifest.json and data/week3_manifest.json back to data/raw/jpa_scholarships.pdf.
  * **Pathway B (CSV/Excel):** Part C output data/pipeline_v1/tabular/prepared_table.csv, traced through data/pipeline_v1/tabular/pipeline_manifest.json and data/week3_manifest.json back to data/raw/jpa_scholarships.xlsx.
* **Source and Access Status (docs/week3_data_inventory.md):**
  * **S01 (jpa_scholarships.pdf):** 22-page unstructured PDF (28,914 chars) scraped from the official JPA Penajaan student portal (2026 Intake Session, scraped Nov 2026). Public government portal data permitted for educational research.
  * **S02 (jpa_scholarships.xlsx, sheet JPA_LSP_Scholarships):** 7 rows x 12 columns covering 7 JPA Latihan Sebelum Perkhidmatan (LSP) schemes (PPN, LSPM, JKPJ, PIDN, DB40, PIL, PPF), scraped from the official JPA Penajaan portal in Nov 2026. Public government portal data permitted for educational research.
* **Audit Population, Sample and Limitations:**
  * **Pathway B (prepared_table.csv):** Checked all 7 rows (7/7 total rows, where 1 row equals 1 scholarship scheme).
  * **Pathway A (prepared_text.jsonl):** Checked a sample of 15 chunks out of 58 total chunks (15/58, where 1 chunk equals 1 JSONL record from paragraph-aware-char-500). The sample covers all 7 schemes (PPN, LSPM, JKPJ, PIDN, DB40, PIL, PPF) plus known problem cases like source URLs, math symbols, and section breaks.
  * **Limitations:** Only 15/58 PDF chunks were checked manually line by line, while the other 43 chunks rely on the Topic 3 automated checks in notebooks/week3_pipeline.ipynb. Later RAG metrics (NFR1, NFR2) are N.V. until Topic 5.

---

## 2. Five-Dimension Quality Scorecard

| Dimension | Finding & Status | Sample / Evidence | Impact on Intended Task (FR1, FR2, RAI4) |
| :--- | :--- | :--- | :--- |
| **Completeness** | **Warning (Observed):** All 6 main columns in prepared_table.csv (programme_code, programme_name, bentuk_penajaan, syarat_umum, syarat_khusus, source_url) are 100% filled across 7/7 rows, but extra_sections is empty in all 7/7 rows and page metadata is None across all 15/15 sampled chunks in prepared_text.jsonl. | docs/week3_data_inventory.md (S02 pandas check) and prepared_text.jsonl (15/15 sampled chunks showing page: None). | Missing page numbers (page: None) makes it harder to show exact page citations required by FR2 and RAI4. |
| **Consistency** | **Warning (Observed):** Both files cover the exact same 7 JPA schemes (PPN, LSPM, JKPJ, PIDN, DB40, PIL, PPF), but prepared_text.jsonl has FPDF latin-1 encoding issues where ? replaces <= and >=, plus broken source_url text split across page breaks. | Observed in 3/15 sampled prepared_text.jsonl chunks and noted in docs/week3_data_inventory.md (S01). | Replacing >= or <= with ? next to CGPA or age numbers (like ? 3.50) can cause the model to misread minimum vs. maximum cutoffs (FR1). |
| **Accuracy** | **Warning (Observed):** 6/7 rows in prepared_table.csv match the scraped source text properly, while 1/7 row (JKPJ) has a cut-off text string in bentuk_penajaan ("Pinjaman Boleh Ubah (PBU" missing the closing bracket and remaining words). | docs/week3_data_inventory.md (S02 inspection evidence) and prepared_table.csv (JKPJ row). | If a student asks about JKPJ sponsorship terms, the answer could miss part of the PBU bond explanation (FR1). |
| **Timeliness** | **Pass for 2026 Intake / Live Changes N.V. (Observed + Not Verified):** Both S01 and S02 were scraped in November 2026 for the 2026 Intake Session (docs/week3_data_inventory.md), though any portal updates made after Nov 2026 are N.V. | docs/week3_data_inventory.md (Version / Date / Owner) and data/week3_manifest.json timestamps. | Data is fresh enough for the 2026 session, but needs periodic re-scraping (NFR4 < 10 min) when new intakes open. |
| **Uniqueness** | **Pass (Observed):** 0 duplicate rows in prepared_table.csv (7/7 unique programme_code values after remove_duplicates=True), and 0 exact duplicate text chunks in the 15/15 sampled prepared_text.jsonl records (58 unique chunks total). | docs/week3_data_inventory.md (S02) and docs/week3_pipeline_decisions.md (Section 2). | Avoids retrieving duplicate chunks and wasting prompt context space. |

---

## 3. Validation Findings

Two checkable rules were created from FR1, RAI4, and the Topic 3 pipeline risks, then tested against our prepared outputs:

| Rule ID | Risk & Related Requirement | Condition and Evidence Source | Items Tested (N) | Observed Result | Action & Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **V1** | **Corrupted <= / >= symbols (?) or broken source_url text in PDF chunks** (FR1 & RAI4) | Sampled chunks in prepared_text.jsonl must not contain ? replacing <= / >= near numbers, and source_url fields must not break across lines. | 15 chunks (prepared_text.jsonl sample) | **12 Pass / 3 Fail** (3 chunks had ? where >= / <= appeared in S01 or line-broken JPA portal URL strings). | **Keep with Warning:** Keep chunks for Topic 4 and V1 testing since the surrounding text is still readable, but switch FPDF to UTF-8 rendering before Topic 5 evaluation. |
| **V2** | **Cut-off sponsorship text or missing main columns** (FR1) | Every row in prepared_table.csv must have filled values in all 6 main columns and matching opening/closing brackets in bentuk_penajaan. | 7 rows (prepared_table.csv) | **6 Pass / 1 Fail** (JKPJ row failed bracket check due to "Pinjaman Boleh Ubah (PBU"). | **Review & Patch Scraper:** Confirmed defect on JKPJ (S02). Keep with warning now, and fix the JKPJ text extraction in the scraper before Topic 5. |

---

## 4. Duplicate, Anomaly and Coverage Findings

* **Duplicates and Anomalies (Observed):**
  * **Duplicates:** 0/7 duplicate rows in prepared_table.csv and 0/15 exact duplicate chunks in prepared_text.jsonl.
  * **Defects vs. Exceptions:**
    * *Defects:* FPDF latin-1 ? replacement characters (3/15 sampled chunks), mid-line URL breaks in jpa_scholarships.pdf, page: None across all 58 chunks, and the cut-off JKPJ bentuk_penajaan value (1/7 rows).
    * *Valid Exceptions:* Having 100% empty values in extra_sections (7/7 rows in prepared_table.csv) is a valid structural exception, not a defect, because the 7 scraped JPA LSP pages only contained standard sections (syarat_umum, syarat_khusus, bentuk_penajaan) with no extra subsections.
* **Task-Relevant Category Coverage:**

| In-Scope Category / Student Need | Expected Evidence | Observed Evidence / Gap | Possible Downstream Effect |
| :--- | :--- | :--- | :--- |
| **1. Socioeconomic / B40 Financial Aid (DB40 vs. Merit Schemes PPN, LSPM, PIDN)** (RAI1 Fairness) | Clear eligibility rules separating B40 household income rules (DB40) from merit-based awards (PPN, LSPM, PIDN). | **Observed (7/7 schemes in prepared_table.csv and 5/15 sampled chunks in prepared_text.jsonl):** DB40 is included alongside merit schemes, but detailed B40 income limits sit mainly in the PDF text where ? symbol errors could hide exact cutoffs. | Could hurt answer accuracy on B40 income questions compared to general queries (RAI1 requires <= 10 percentage points difference across groups). |
| **2. Overseas vs. Local Study Tracks (JKPJ, PPN, PIL, PPF vs. PIDN, LSPM)** (FR1 & FR2) | Clear breakdown of target countries, study levels, and Pinjaman Boleh Ubah (PBU) bond terms with working source_url values. | **Observed (7/7 rows in prepared_table.csv and 10/15 sampled chunks):** All local and overseas programmes are covered, but JKPJ has cut-off bentuk_penajaan text in the table, and PDF chunks lack page numbers (page: None). | Comparing JKPJ and PIDN bond terms may lose citation accuracy (FR2) or leave out PBU details. |

* **Limits of Evidence:** Coverage covers all 7 scraped JPA LSP schemes in S01 and S02, but does not yet include non-JPA university endowment bursaries mentioned in week1_project_scope.md.

---

## 5. Bias Assessment

* **Identified Bias Risk (Pipeline-Induced and Representation Risk):**
  * **Reasoning:** Topic 3 scraping and PDF generation (scrape_utm_scholarships.py + FPDF latin-1 encoding + paragraph-aware-char-500 splitting in docs/week3_pipeline_decisions.md) -> Inequality signs (>=, <=) in CGPA, age, and income rules turn into ? in prepared_text.jsonl, JKPJ text gets cut off in prepared_table.csv, and page numbers become None -> Later retrieval and LLM answers could perform worse on strict number cutoff queries (like B40 income ceilings or minimum SPM/CGPA grades) than on general questions (RAI1 fairness risk) -> Proposed control: Regenerate jpa_scholarships.pdf using a UTF-8 library (like fpdf2 with a Unicode font), record page numbers per chunk, and fix the JKPJ scraper field extraction before Topic 5 testing.
* **Fairness Boundary:** This flags a possible pipeline-induced risk only. Actual system fairness (RAI1) cannot be claimed until group testing is run in Topic 5 (docs/week2_requirements.md).

---

## 6. Privacy, Rights and Governance

* **Provenance and Versioning (data/week3_manifest.json & pipeline_manifest.json):**
  * Both data/pipeline_v1/documents/prepared_text.jsonl and data/pipeline_v1/tabular/prepared_table.csv trace directly via SHA-256 hashes (source_sha256, prepared_sha256) and UTC timestamps in data/week3_manifest.json and pipeline_manifest.json back to data/raw/jpa_scholarships.pdf (S01) and data/raw/jpa_scholarships.xlsx (S02), scraped from the official JPA Penajaan portal (2026 Intake Session, Nov 2026).
* **Rights and Permissions (docs/week3_data_inventory.md):**
  * Collected from an official public Malaysian government portal (Jabatan Perkhidmatan Awam Malaysia) for non-commercial academic coursework. Only public scholarship guidelines are stored.
* **Privacy and Sensitive Data (RAI3):**
  * **Observed:** 0 personal identifiable information (PII) records exist in S01, S02, prepared_text.jsonl, or prepared_table.csv (no student IC/Passport numbers, bank details, phone numbers, or applicant data).
* **Consent / Collection Basis:**
  * Individual user consent does not apply because no personal data was collected. All records come from public announcements published by JPA.
* **Ongoing Maintenance and Concrete Safeguards:**
  * **Owner and Revalidation Trigger:** Maintained by Muhammad Iman Hakimi Bin Abu Supian. Re-scraping and manifest updates (NFR4 < 10 minutes) will be triggered whenever JPA opens a new intake session or updates circulars on the official JPA Penajaan portal.
  * **Concrete Safeguards:** (1) Add an automated check in notebooks/week3_pipeline.ipynb (Cell 9) to fail if ? replacement characters or broken source_url strings appear in prepared chunks. (2) Enforce RAI3 input filtering so student PII entered during live chat is never logged or sent to external APIs.

---

## 7. Mitigation and Impact on Requirements

| Priority Improvement | Owner & Timeline | Affected Topic 2 Requirements & Evaluation Criteria | Residual Risk After Mitigation |
| :--- | :--- | :--- | :--- |
| **1. Switch PDF Generation to UTF-8 and Keep Page Numbers:** Regenerate jpa_scholarships.pdf with UTF-8 font support so >= and <= signs and source_url strings stay intact, and record actual page numbers in prepared_text.jsonl. | Muhammad Iman Hakimi - Before Topic 5 retrieval and generation testing. | **FR1** (CGPA/income accuracy), **FR2 / RAI4** (100% citation presence and >= 95% source match in docs/week2_evaluation_criteria.md), and **NFR2** (>= 85% correctness). | Sub-section headings inside long PDF pages may still need cross-checking with prepared_table.csv. |
| **2. Fix JKPJ Text Truncation in Scraper:** Patch HTML parsing for JKPJ bentuk_penajaan ("Pinjaman Boleh Ubah (PBU...") in jpa_scholarships.xlsx and prepared_table.csv, then re-run SHA-256 manifest checks (Cell 9). | Muhammad Iman Hakimi - Before Topic 5 baseline evaluation. | **FR1** (complete JKPJ sponsorship details) and **RAI1** (consistent correctness across overseas and local programmes). | Corpus still covers only the 7 JPA LSP schemes until university bursary PDFs are added. |

---

## 8. Quality-Gate Decision

* **Decision:** **GO WITH CONDITIONS**
* **Audited Scope:** data/pipeline_v1/documents/prepared_text.jsonl (58 chunks, 15 sampled) and data/pipeline_v1/tabular/prepared_table.csv (7 rows, 7 inspected) for AI-Finder-Scholarship (Topic 4 audit stage).
* **Justification (Observed Evidence):**
  1. **Verified Lineage, Rights, Uniqueness and Zero PII:** Both outputs trace via SHA-256 hashes (data/week3_manifest.json and pipeline_manifest.json) to permitted public JPA sources (S01, S02), with 0 duplicates and 0 PII records (RAI3).
  2. **Complete Core Scheme Coverage:** All 7 target JPA LSP schemes (PPN, LSPM, JKPJ, PIDN, DB40, PIL, PPF) are present and clean enough to start Topic 5 retrieval work once the encoding and cut-off bugs are fixed.
* **Mandatory Conditions to Proceed to Topic 5:**
  1. Fix FPDF latin-1 character replacement (? for >= and <=), broken source_url lines, and page: None metadata in prepared_text.jsonl (V1).
  2. Fix the cut-off bentuk_penajaan field for JKPJ in prepared_table.csv (V2) and update the manifest SHA-256 hashes.
* **Residual Risks:** Scope currently covers the 7 JPA LSP schemes (S01 and S02) rather than university endowment bursaries, and portal changes after Nov 2026 are N.V. until re-scraping.
* **Re-Review Trigger:** Re-check V1 and V2 on the regenerated prepared_text.jsonl and prepared_table.csv right after fixing the scraper and PDF script, before running the 30-query Topic 5 test set (docs/week2_evaluation_criteria.md).