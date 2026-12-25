# 📊 Workora Data Analytics — Task 1 Report
## 🧹 Data Cleaning & Structural Validation

> **Prepared by:** Gaurav Pandey  
> **Dataset:** Zephyrlink Fibre Customer Export (Synthetic Practice Data)  
> **Export Date:** 30 November 2026  

---

## 🎯 Executive Summary
This report documents the end-to-end cleaning, standardization, and validation of the **Zephyrlink Fibre** customer dataset. Starting from **4,038 raw records**, the pipeline systematically resolved duplicates, formatting inconsistencies, invalid values, and missing entries—resulting in a pristine, analytics-ready dataset of **4,000 unique customer accounts** backed by **6 audit flag columns**.

### 🌟 Key Highlights at a Glance
| Metric | Value | Note |
| :--- | :---: | :--- |
| 👥 **Unique Customer Accounts** | **4,000** | Down from 4,038 raw rows |
| 📉 **Churned Customers** | **863 (21.6%)** | 3,137 active (78.4%) |
| 💳 **Top Payment Method** | **UPI AutoPay** | 1,865 customers (46.6%) |
| ✅ **Validation Checks Passed** | **8 / 8 (100%)** | Zero structural errors remaining |

---

## 🔄 Row Count Reconciliation
| Stage | Row Count | Description |
| :--- | :---: | :--- |
| 📥 **Raw Input Rows** | `4,038` | Original `zephyrlink_customers_raw.csv` |
| 🗑️ Exact Duplicates Removed | `-30` | Identical copies dropped to prevent double-counting |
| ⚔️ Conflicting Duplicate IDs Removed | `-8` | 8 repeated `CustomerID`s; kept first record per task-kit guidance |
| ✨ **Final Clean Rows** | **`4,000`** | **100% unique `CustomerID`s** |

---

## 🛠️ Part A: Data Quality Issues & Resolutions

| 🚨 Problem Identified | 📍 Affected Scope | ✅ Decision & Rationale |
| :--- | :--- | :--- |
| **Exact Duplicate Records** | 30 rows | Removed exact copies; identical rows would count one account twice. |
| **Repeated `CustomerID`s with Conflicts** | 8 IDs (8 extra rows) | Kept the first record as conflicting fields lacked decisive evidence (follows task-kit guidance). |
| **Mixed Headers, Spaces & Casing** | All 18 columns | Renamed all columns to clean data-dictionary names and trimmed whitespace. |
| **Mixed Date Formats** | Date columns | Parsed 4 formats and standardized to ISO `YYYY-MM-DD`. Retained blank `ChurnDate` for active users. |
| **Categorical Variants & Abbreviations** | City, State, Contract, Payment | Mapped aliases (e.g., *Cochin* → *Kochi*, *2 yr* → *Two year*) and expanded state abbreviations (e.g., *MH* → *Maharashtra*). |
| **Boolean / Flag Variants** | 3 flag columns | Standardized `Y/N` and `1/0` to `Yes/No`. |
| **100x Overstated Monthly Charges** | 4 rows | Divided by 100 **only** when the result matched a valid plan, contract, or add-on price. |
| **Invalid Tenure (`-1` or `999`)** | 5 rows | Recomputed whole months from `SignupDate` to `ChurnDate` (or export date `2026-11-30`). |
| **Impossible Data Usage (`9999 GB`)** | 3 rows | Set to blank and flagged, as values exceeded the dictionary's `1,400 GB` ceiling. |
| **Churned = `Yes` with No `ChurnDate`** | 2 rows | Changed to `No` because tenure runs to the export date with no recorded churn date. |

---

## 🧩 Part B: Missing Value & Imputation Strategy

| 📋 Column | 🔢 Count | 💡 Decision & Rationale |
| :--- | :---: | :--- |
| `Gender` | 60 blanks | **Retained blank** — guessing would invent personal customer data. |
| `AgeBand` | 15 blanks | **Retained blank** — no reliable source field supports an estimate. |
| `SupportTickets90d` | 40 blanks | **Retained blank** — no defensible imputation rule provided. |
| `MonthlyChargeINR` | 25 missing | **Imputed & flagged** — 21 positive-tenure values inferred from `TotalCharges / Tenure` against valid plan prices; 4 new customers filled with list price + applicable streaming fee. |
| `TotalChargesINR` | 279 zero-tenure + 12 `NA` | Set 279 new-customer totals to `0`. Estimated 12 `NA` totals as `MonthlyChargeINR × TenureMonths` and flagged (~3% max variance allowed). |
| `ChurnDate` | 3,137 blanks | **Retained blank** — expected for active (`Churned = No`) accounts. |
| `AvgMonthlyDataGB` | 3 invalid | **Set blank & flagged** — no reliable replacement exists. |

---

## ✅ Part C: Final Structural Validation Checks

| Validation Rule | Status | Result Details |
| :--- | :---: | :--- |
| One row per `CustomerID` | 🟢 **PASS** | 4,000 rows and 4,000 unique IDs. |
| ISO dates; no churn before signup | 🟢 **PASS** | All parsed dates valid; zero chronological anomalies. |
| `Churned = Yes` iff `ChurnDate` filled | 🟢 **PASS** | 100% consistent after documented corrections. |
| `MonthlyChargeINR` in `[399, 2148]` | 🟢 **PASS** | Observed range: `399` – `2,148`. |
| `TenureMonths` in `[0, 47]` | 🟢 **PASS** | Observed range: `0` – `46`. |
| `SupportTickets90d` in `[0, 10]` (when present) | 🟢 **PASS** | Observed range: `0` – `6`; unknowns kept blank. |
| `AvgMonthlyDataGB` in `[8, 1400]` (when present) | 🟢 **PASS** | 3 invalid entries blanked and flagged. |
| Raw file preserved unchanged | 🟢 **PASS** | Clean output saved separately as `zephyrlink_customers_clean.csv`. |

---

## 📈 Part D: Customer Insights Breakdown

### 💳 Payment Method Distribution
| Payment Method | Customers | Share (%) |
| :--- | :---: | :---: |
| **UPI AutoPay** | 1,865 | **46.6%** |
| **Credit card** | 880 | **22.0%** |
| **Net banking** | 639 | **16.0%** |
| **Cash at store** | 616 | **15.4%** |

### 🚪 Churn Status Distribution
| Churned | Customers | Share (%) |
| :--- | :---: | :---: |
| **No (Active)** | 3,137 | **78.4%** |
| **Yes (Churned)** | 863 | **21.6%** |

---

## 📎 Audit Trail & Deliverables
To ensure full transparency and reproducibility, **6 audit flag columns** were appended to the cleaned dataset (`zephyrlink_customers_clean.csv`, final shape: `4,000 rows × 24 columns`):
- `MonthlyChargeFilled`
- `TotalChargesEstimated`
- `AvgMonthlyDataFlag`
- `TenureMonthsRepaired`
- `MonthlyChargeCorrected100x`
- `ChurnStatusCorrected`

**Included Artifacts:**
- 📄 Cleaned CSV (`zephyrlink_customers_clean.csv`)
- 📓 Reproducible Jupyter Notebook (`.ipynb`)
- 📑 PDF Cleaning Log (`workora_task_1_cleaning_log.pdf`)

*Note: All company and customer records are synthetic practice data from the supplied Workora kit.*
