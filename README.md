# ONCO-MOCK-001: Phase II Oncology Clinical Data Management Portfolio

**Author:** Selvakumar A  
**Target Roles:** Clinical Data Associate (CDA) / Clinical Data Coordinator (CDC)  
**EDC Platform:** Castor CDMS (`ONCO-MOCK-001`)  
**Therapeutic Area:** Oncology (Phase II Solid Tumor Safety & Laboratory Evaluation)  
**Standards:** ICH-GCP E6(R3), ALCOA+, CDISC CDASH, NCI-CTCAE v5.0  

---

## 1. Project Overview
This repository showcases an end-to-end **Clinical Data Management (CDM)** workflow simulating a Phase II Solid Tumor clinical trial across **10 enrolled participants (`110001`–`110010`)** at **Amrita Oncology Site**. It demonstrates eCRF database build, real-time warning validation setup, programmatic cross-form edit checks, central laboratory reconciliation, and discrepancy query management.

---

## 2. Repository Contents
| File / Folder | Description |
| :--- | :--- |
| `ONCO-MOCK-001_Final_CDM_Portfolio_Workbook.xlsx` | 5-tab automated CDM workbook (`Dashboard`, `Visit_Details`, `Edit_Check_Engine`, `Queries_Raised`, `Lab_Reconciliation`) |
| `ONCO-MOCK-001_DMP_and_Interview_Guide.docx` | Data Management Plan (DMP) summary, eCRF specifications, query log, and interview walkthrough |
| `screenshots/` | Castor EDC build screenshots: Study Forms, Participants (`110001`–`110010`), Validations, and 13 Open Queries |

---

## 3. Castor EDC Database Design (3 Visits & 8 eCRFs)
* **Visit 1 — Screening (Day -14 to Day 0):**
  * `Demographics & Consent`: `SUBJID`, `AGE`, `SEX`, `CANCERTYP`, `ECOG`, `VISITDATE`
  * `Baseline Tumor & Vitals`: `LESION_MM` (Target Lesion Size in mm)
  * `Lab Results`: `HB_SCR`, `ANC_SCR`, `PLT_SCR`, `AST_SCR`, `ALT_SCR`
* **Visit 2 — Cycle 1 Day 15 (Day 1 to Day 15):**
  * `Drug Administration`: `VISITDATE_C1D15`, `DOSE_ADMIN`
  * `Lab Results`: `HB_C1D15`, `ANC_C1D15`, `PLT_C1D15`, `AST_C1D15`, `ALT_C1D15`
* **Visit 3 — Day 28 End of Treatment (EOT):**
  * `Adverse Events`: `AEYN`, `AETERM`, `AEGRADE` (Conditional dependency on `AEYN = Yes`)
  * `Concomitant Medication`: `CMYN`, `CMTRT` (Conditional dependency on `CMYN = Yes`)
  * `End Of Study`: `VISITDATE_D28`, `EOSSTAT`, `EOSTERM` (Conditional dependency on `EOSSTAT = Early Termination`)

---

## 4. Data Review, Edit Checks & Query Management (13 Queries Raised)
In accordance with standard CDM role segregation (where the **CDA/CDC** identifies discrepancies and raises clear queries, **Site CRC** resolves them against source records, and the **Clinical Data Manager** verifies and closes them), **13 discrepancies** were identified and logged in Castor EDC under `Open (New)` status:
1. **`110003` (`Q-001`):** EOS marked `Completed`, but Day 28 visit date (`VISITDATE_D28`) is blank.
2. **`110004` (`Q-002`):** Visit 2 date (`2026-11-04`) precedes Screening date (`2026-11-06`).
3. **`110005` (`Q-003`):** CTCAE Grade 3 Neutropenia reported, but Concomitant Medication (`CMYN`) is `No`.
4. **`110006` (`Q-004`, `Q-005`):** Baseline Hemoglobin `9.8 g/dL` (Grade 2 Anemia) waiver check; `Early Termination` selected without `EOSTERM` reason.
5. **`110007` (`Q-006` to `Q-011`):** Missing Visit 2 Date and all 5 Visit 2 laboratory results (`HB`, `ANC`, `PLT`, `AST`, `ALT`).
6. **`110008` (`Q-012`) & `110010` (`Q-013`):** Central laboratory vendor reconciliation discrepancies (`HB` `13.2` vs `12.6 g/dL`; `ANC` `2.4` vs `1.9 x 10^9/L`).
