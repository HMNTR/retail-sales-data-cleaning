# Retail Sales Data Cleaning & Quality Audit Pipeline

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.2.3-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2.3.5-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![ReportLab](https://img.shields.io/badge/PDF%20Reporting-ReportLab-2B579A)
![XlsxWriter](https://img.shields.io/badge/Excel%20Audit-XlsxWriter-217346)

An auditable, non-destructive Python data cleaning and quality validation pipeline for retail transaction datasets (`.csv`, `.xlsx`, `.xls`). Built as an **independent portfolio case study** simulating a real-world freelance data-cleaning engagement, demonstrating deterministic schema enforcement, exact-precision financial parsing, duplicate reconciliation, category-level MAD outlier detection, and automated stakeholder-ready reporting.

---

## Project Overview

This repository is a personal **Data Cleaning and Preprocessing portfolio case study** (not paid client work) designed to simulate the standards, deliverables, and audit controls of a real-world retail analytics engagement.

Implemented in a self-contained Jupyter Notebook ([`retail_sales_cleaning.ipynb`](retail_sales_cleaning.ipynb)), the pipeline covers raw data inspection, initial profiling, missing value treatment, data type and categorical standardization, business-rule validation, duplicate detection, statistical outlier flagging (MAD with IQR fallback), row- and cell-level transformation logging, and independent post-serialization verification.

**Intended users:**
- Data analysts and analytics engineers preparing retail transaction exports for BI dashboards or downstream modeling.
- Finance and operations reviewers who require row-level traceability before correcting or reconciling disputed orders.
- Technical recruiters and engineering managers evaluating reproducible, audit-grade data engineering practices.

**Practical value:** Rather than silently dropping bad rows or imputing missing prices, the pipeline separates clean records from records requiring factual investigation, preserves exact financial decimals, logs every cell transformation, and produces both a 15-sheet Excel audit workbook and an executive PDF data quality assessment report in every run.

---

## Business Problem

Raw retail sales exports collected across point-of-sale systems, spreadsheets, and regional branches frequently suffer from:
- **Inconsistent formatting:** mixed date formats (`YYYY-MM-DD` and `DD/MM/YYYY`), trailing whitespace, and inconsistent casing in categories, cities, and payment methods.
- **Invalid business values:** impossible calendar dates (e.g., `2026-02-30`), negative or fractional item quantities, zero unit prices, or discounts exceeding 100%.
- **Ambiguous duplicates:** repeated `order_id` entries that may either be harmless exact copies or conflicting records with different quantities or prices.
- **Unverified bulk anomalies:** unusually large order quantities or unit prices that distort revenue summaries if left unflagged, yet should not be deleted without supporting documentation.
- **Silent corruption risks:** floating-point rounding on monetary fields, accidental overwriting of source files, or spreadsheet formula injection when opening untrusted CSV/Excel exports.

This pipeline addresses these issues by enforcing strict schema and business-rule gates, quarantining invalid or conflicting records with their original raw values intact, retaining statistical outliers with explicit warning flags, and proving 1:1 row reconciliation across every run.

---

## Key Features

- **Immutable source handling:** Computes a SHA-256 digest of the input file before processing and re-verifies it at validation time; existing run outputs are never overwritten (subsequent runs automatically write to timestamped `output/run_<timestamp>/` directories).
- **Pre-pandas schema validation:** Inspects raw headers before `pandas` can auto-rename duplicate columns, maps space/case aliases to canonical names, rejects malformed row lengths, and reports any extra columns.
- **Zero financial imputation:** Uses Python's `decimal.Decimal` for `quantity`, `unit_price`, and `discount` so monetary values are parsed with exact precision and missing financial fields are never silently replaced with zero.
- **Two-tier duplicate classification:** Deduplicates exact copies (after approved formatting normalization) while quarantining entire conflicting `order_id` groups so disputed orders never enter the clean dataset.
- **Category-level statistical outlier detection:** Applies Median Absolute Deviation (MAD) modified Z-scores per product category and variable, with automatic Interquartile Range (IQR) fallback and explicit documentation of small-sample or zero-dispersion limitations.
- **Independent post-serialization validation:** Re-reads the serialized `cleaned_sales.csv` text in memory and runs 10 automated acceptance checks. If any critical check fails, outputs are prefixed with `provisional_`, a `diagnostic_report.pdf` is generated, and execution halts with a `RuntimeError`.
- **Client-ready deliverables with spreadsheet hardening:** Generates a 15-sheet Excel audit workbook (`xlsxwriter` with `strings_to_formulas=False` and `strings_to_urls=False` to prevent CSV/Excel formula injection) and a 3-page A4 PDF data quality report (`reportlab`).

---

## Technology Stack

| Technology | Verified Version | Purpose |
| :--- | :--- | :--- |
| **Python** | `3.12.16` | Core runtime environment |
| **pandas** | `2.2.3` | Tabular profiling, grouping, transformation, and CSV/Excel I/O |
| **NumPy** | `2.3.5` | Numerical arrays, finiteness checks, and summary profiling |
| **matplotlib** | — | Generation of embedded data quality charts (`180 DPI` PNG) |
| **ReportLab** | — | Multi-page A4 executive PDF report generation |
| **XlsxWriter** | — | 15-sheet formatted Excel audit workbook export with formula-injection protection |
| **openpyxl** | — | Optional `.xlsx` input reading |
| **xlrd** | — | Optional legacy `.xls` input reading |
| **Python Standard Library** | Built-in | `decimal`, `csv`, `hashlib`, `re`, `pathlib`, `datetime`, `collections`, `io` |

*Note: Exact package versions are listed only where verified from notebook execution outputs.*

---

## Data Pipeline Architecture

```mermaid
flowchart TD
    A["Raw Input File (.csv / .xlsx / .xls)"] --> B["SHA-256 Hash & Pre-Pandas Schema Validation"]
    B --> C["Initial Data Profiling (Missingness, Numeric, Categories, Raw Duplicates)"]
    C --> D["Standardization (Whitespace, Strict Dates, Decimal Parsing, Vocabulary Mapping)"]
    D --> E["Cell-Level Change Log"]
    D --> F["Business Rule Evaluation (7 Required Fields & Domain Constraints)"]
    F --> G["Duplicate Classification by order_id"]

    G -->|"Exact copy after normalization"| H["Excluded Duplicate Copies (3 rows)"]
    G -->|"Conflicting ID group or rule violation"| I["Investigation Records (14 rows, Raw Values + ERROR)"]
    G -->|"Valid & unique"| J["Cleaned Candidates (108 rows)"]

    J --> K["Category-Level Anomaly Detection (MAD with IQR Fallback)"]
    K --> L["Flag Optional Nulls & Statistical Outliers (WARNING vs VALID)"]
    L --> M["Post-Serialization Reload & 10 Automated Acceptance Checks"]

    M -->|"All 10 Checks Pass"| N["Final Deliverables (output/ or output/run_timestamp/)"]
    M -->|"Any Critical Check Fails"| O["Provisional Deliverables + diagnostic_report.pdf + RuntimeError"]

    N --> N1["cleaned_sales.csv"]
    N --> N2["investigation_records.csv"]
    N --> N3["transformation_summary.xlsx (15 sheets)"]
    N --> N4["data_quality_report.pdf (3 pages)"]
```

---

## Project Structure

```text
retail-sales-data-cleaning/
├── retail_sales_cleaning.ipynb          # Main end-to-end data cleaning, validation, and reporting notebook
├── dirty_sales_freelance_stage3.csv     # Sample simulated retail sales dataset (125 records x 9 columns)
├── README.md                            # Project documentation
├── docs/
│   └── images/
│       └── data_quality_summary.png     # Extracted visual summary chart from notebook execution
└── output/                              # Created at runtime (never overwrites existing runs)
    ├── cleaned_sales.csv
    ├── investigation_records.csv
    ├── transformation_summary.xlsx
    └── data_quality_report.pdf
```

*Note: In the default configuration cell, the notebook checks `upload/dirty_sales_freelance_stage3.csv` first and falls back to `dirty_sales_freelance_stage3.csv` in the working directory.*

---

## Dataset Description

The included dataset (`dirty_sales_freelance_stage3.csv`) is a **simulated freelance retail sales dataset** used to demonstrate and validate the pipeline. It contains **125 transaction records** across **9 columns**, spanning valid transaction dates from **2026-01-01 to 2026-03-30** (`SHA-256: 746b7ab4d5abf41a9f25382cd9c57e952ca20d9e4d087669fd0fc1f7af3b5741`).

### Data Dictionary

| Column | Requirement | Expected Type / Format | Validation & Normalization Rules | Raw Missing | Raw Distinct |
| :--- | :--- | :--- | :--- | :---: | :---: |
| `order_id` | Required | String (text ID) | Preserves case and leading zeroes; must be non-missing and unique in cleaned output | 0 (0.0%) | 120 |
| `date` | Required | ISO Date (`YYYY-MM-DD`) | Parses native Excel dates, `YYYY-MM-DD`, or `DD/MM/YYYY`; strict calendar check | 0 (0.0%) | 72 |
| `customer_id` | Required | String (text ID) | Preserves case and leading zeroes; must be non-missing | 0 (0.0%) | 40 |
| `category` | Required | Categorical | Case-insensitive match to approved list: `Laptop`, `Monitor`, `Accessories` | 1 (0.8%) | 6 |
| `quantity` | Required | Positive Integer (`Decimal`) | Finite decimal, `quantity > 0`, exact integer (`q == q.to_integral_value()`) | 1 (0.8%) | 8 |
| `unit_price` | Required | Positive Number (`Decimal`) | Finite decimal, `unit_price > 0`; no floating-point rounding or imputation | 1 (0.8%) | 16 |
| `discount` | Required | Percentage (`Decimal`) | Finite decimal, `0 <= discount <= 100` | 1 (0.8%) | 6 |
| `city` | Optional | Categorical | Case-insensitive normalization for `Jakarta`, `Bandung`, `Semarang`, `Surabaya`, `Yogyakarta`; nulls retained with `WARNING` | 1 (0.8%) | 9 |
| `payment_method` | Optional | Categorical | Case-insensitive normalization for `Cash`, `Credit Card`, `Bank Transfer`, `E-Wallet`; nulls retained with `WARNING` | 1 (0.8%) | 7 |

*Data availability & privacy:* `dirty_sales_freelance_stage3.csv` is synthetic/simulated data containing no real customer names, contact details, or confidential business records.

---

## Methodology

### 1. Ingestion and Schema Validation
Files are parsed with `csv.reader(..., strict=True)` (UTF-8 with BOM support) or `pd.read_excel(..., header=None, dtype=object, keep_default_na=False)` so raw strings and duplicate headers are inspected before `pandas` applies type inference or deduplicates column names. Logical `source_row` indices start at `2` (treating the header as row `1`) for direct reconciliation with spreadsheet row numbers.

### 2. Standardization and Business-Rule Checks
- Whitespace is stripped from all fields, and approved case/spacing variants in `category`, `city`, and `payment_method` are mapped to canonical labels.
- Dates are parsed strictly (`YYYY-MM-DD` and `DD/MM/YYYY`) into ISO-8601 format; invalid calendar dates (e.g., `2026-02-30`) remain visible as raw strings and trigger `Invalid date`.
- Financial fields (`quantity`, `unit_price`, `discount`) are parsed via `decimal.Decimal` to avoid binary floating-point drift. Every cell modification is logged with `before` and `after` values.

### 3. Duplicate Classification
Records with non-missing `order_id` values are grouped after allowed formatting normalization:
- **Exact duplicate after normalization:** All 9 canonical fields match. The first source occurrence is retained (and still evaluated against business rules), while subsequent copies are recorded in `EXCLUDED_DUPLICATE` with a reference to `retained_source_row`.
- **Conflicting duplicate:** Multiple distinct canonical records share the same `order_id` (e.g., `T0021` with quantities `4` vs `5`, and `T0081` with quantities `1` vs `2`). The entire group is quarantined to `INVESTIGATION` with `Conflicting duplicate`.
- Missing `order_id` values are never deduplicated.

### 4. Statistical Anomaly Detection
Applied exclusively to valid, deduplicated records (`cleaned`) grouped by `category` for `quantity` and `unit_price`:

- **Primary estimator — Modified Z-Score (MAD):** Used when group size $n \ge \text{MIN\_GROUP\_SIZE}$ ($10$) and $\text{MAD} > 0$:
  $$\text{MAD} = \operatorname{median}\left(|x_i - \tilde{x}|\right), \qquad M_i = \frac{0.6745 \cdot (x_i - \tilde{x})}{\text{MAD}}$$
  A record is flagged as a potential outlier when $|M_i| > 3.5$ (`MAD_THRESHOLD`).

- **Fallback estimator — Interquartile Range (IQR):** Used when $\text{MAD} = 0$ and $\text{IQR} = Q_3 - Q_1 > 0$:
  $$x_i < Q_1 - 1.5 \cdot \text{IQR} \quad \text{or} \quad x_i > Q_3 + 1.5 \cdot \text{IQR}$$

- **Non-destructive flagging:** Flagged outliers remain in `cleaned_sales.csv` with `quality_status = WARNING` and a descriptive `quality_note`, allowing analysts to verify legitimate bulk purchases against source receipts.

### 5. Post-Serialization Reconciliation
Before writing files to disk, the notebook serializes `cleaned_sales.csv` and `investigation_records.csv` in memory, reloads the CSV text as strings, re-parses and re-evaluates all business rules, and asserts 10 acceptance checks (including source SHA-256 immutability and exact `Decimal` equality on `unit_price` and `discount`).

### 6. Record Disposition Policy & Data Integrity Principles

A core design goal of this case study is **preserving data integrity, maintaining a complete audit trail, and avoiding unnecessary data deletion**. Every input row is assigned to exactly one disposition:

| Disposition Category | Scope in This Pipeline | Verified Count | Rationale & Integrity Safeguard |
| :--- | :--- | :---: | :--- |
| **Automatically corrected records** | Valid records with unambiguous formatting issues only (`DD/MM/YYYY` dates, leading/trailing spaces, or case variants in `category`, `city`, `payment_method`) | `17` rows (`17` cell edits) | Safe, deterministic normalization that never alters business meaning or financial figures; every edit is recorded with `before`/`after` values in the `Cell changes` audit sheet. |
| **Records retained without modification** | Valid records requiring zero cell edits (`85` with `VALID` status; `6` with `WARNING` status due to optional nulls or MAD outliers) | `91` rows | Preserves clean source transactions untouched; statistical outliers and optional nulls are annotated rather than deleted or imputed. |
| **Records excluded from analysis** | Exact duplicate copies across all 9 canonical fields after formatting normalization (`T0061`, `T0008`, `T0031`) | `3` rows | Prevents double-counting in downstream aggregations while linking each excluded copy to its `retained_source_row` in `Row audit` and `Duplicate groups`. |
| **Records flagged for manual investigation** | Non-compliant rows (missing required fields, invalid dates/quantities/prices/discounts) and all rows belonging to conflicting `order_id` groups | `14` rows | Prevents silent corruption or guessed financial imputation; quarantined in `investigation_records.csv` with **unmodified raw values** and explicit `ERROR` reasons for source-system verification. |

*Note: Two of the 17 automatically corrected rows (`DD/MM/YYYY` date and trailing-space city) also triggered MAD unit-price outlier warnings, so `17 + 91 = 108` cleaned records, of which `8` carry `WARNING` status (`6` MAD outliers + `2` missing optional fields) and `100` carry `VALID` status.*

---

## Installation and Setup

### Prerequisites
- Python `3.12+` (verified on `3.12.16`)
- Jupyter Notebook or JupyterLab

### 1. Clone the Repository
```bash
git clone https://github.com/HMNTR/retail-sales-data-cleaning.git
cd retail-sales-data-cleaning
```

### 2. Create and Activate a Virtual Environment

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies
```bash
pip install pandas numpy matplotlib openpyxl xlrd xlsxwriter reportlab jupyter
```

---

## How to Run

1. Launch Jupyter:
   ```bash
   jupyter notebook retail_sales_cleaning.ipynb
   ```
2. *(Optional)* Adjust parameters in **Cell 1 (`1. Configuration and agreed rules`)**:
   - `INPUT_PATH`: Path to your `.csv`, `.xlsx`, or `.xls` sales file (defaults to `upload/dirty_sales_freelance_stage3.csv`, falling back to `dirty_sales_freelance_stage3.csv`).
   - `SHEET_NAME`: Target Excel sheet index or exact sheet name (default: `0`).
   - `OUTPUT_DIR`: Destination directory for deliverables (default: `output`).
   - `MAD_THRESHOLD` (`3.5`), `IQR_MULTIPLIER` (`1.5`), `MIN_GROUP_SIZE` (`10`): Statistical outlier detection thresholds.
3. Run all cells in order (**Kernel -> Restart & Run All**).
4. Inspect the generated files in `output/` (or `output/run_<YYYYMMDD_HHMMSS_ffffff>/` if `output/` already contains deliverables from an earlier run).

---

## Results and Evaluation

All metrics below are verified directly from the recorded execution outputs of `retail_sales_cleaning.ipynb` and deterministic inspection of `dirty_sales_freelance_stage3.csv`.

### Verified Data Quality Summary

| Quality Dimension / Metric | Before Cleaning (Raw) | After Cleaning (Cleaned Output) | Improvement / Disposition |
| :--- | :---: | :---: | :--- |
| **Total records** | `125` | `108` (`86.4%` retained) | `100%` reconciled (`108` cleaned + `14` investigation + `3` excluded) |
| **Missing values (total cells)** | `6` cells across 6 columns | `2` cells across 2 optional columns | `66.7%` reduction; `0` missing values across all 7 required columns |
| **Missing required fields** | `4` rows (`category`, `quantity`, `unit_price`, `discount`) | `0` rows (`0.0%`) | `100%` required-field completeness (4 rows routed to investigation) |
| **Missing optional fields** | `2` rows (`city`, `payment_method`) | `2` rows (annotated `WARNING`) | Retained without imputation; explicitly documented in `quality_note` |
| **Exact duplicate copies** | `3` copies (`T0061`, `T0008`, `T0031`) | `0` duplicates | `100%` deduplicated; linked to `retained_source_row` in audit log |
| **Conflicting duplicate groups** | `2` groups / `4` rows (`T0021`, `T0081`) | `0` conflicts | Entire conflicting groups isolated in `investigation_records.csv` |
| **Invalid domain values** | `6` rows (2 dates, 2 quantities, 1 price, 1 discount) | `0` violations | `100%` business-rule compliance verified after CSV reload |
| **Total investigation records** | — | `14` rows (`11.2%`) | `10` rule violations + `4` conflicting duplicate rows quarantined |
| **Automatically standardized rows** | `17` formatting inconsistencies | `0` inconsistencies | `17` cell edits (`5` dates, `5` categories, `4` cities, `3` payment methods) |
| **Flagged records (`WARNING`)** | — | `8` rows (`7.4%` of cleaned) | `6` MAD statistical outliers + `2` missing optional fields retained |
| **Validation status & checks** | — | `PASSED WITH WARNINGS` (`10 / 10` checks) | Source SHA-256 unchanged; zero financial imputation confirmed |

*Interpretation:* Every input record is accounted for with zero silent loss (`108 + 14 + 3 = 125`). The run status is `PASSED WITH WARNINGS` because all 10 structural and integrity acceptance checks succeeded, while 14 records require factual reconciliation against an authoritative transaction system and 8 valid records carry `WARNING` flags for analyst review.

### Anonymized Before-and-After Examples

The examples below are drawn from `dirty_sales_freelance_stage3.csv` with transaction and customer identifiers masked (`T0XXX` / `C0XX`) to illustrate how each data quality issue is handled:

| Issue Type | Anonymized Record (Before) | Output Representation (After) | Disposition & Action |
| :--- | :--- | :--- | :--- |
| **Mixed date format** | `T0XXX`, `07/02/2026`, `Accessories`, qty `1` | `date = 2026-02-07`, `quality_status = VALID` | **Cleaned (Auto-standardized)** — converted `DD/MM/YYYY` to ISO-8601; logged in `Cell changes` |
| **Inconsistent category** | `T0XXX`, `' laptop '` (whitespace & lowercase) | `category = Laptop`, `quality_status = VALID` | **Cleaned (Auto-standardized)** — trimmed and mapped via `CATEGORY_MAP` |
| **Inconsistent city** | `T0XXX`, `'SEMARANG '` (uppercase & space) | `city = Semarang`, `quality_status = VALID` | **Cleaned (Auto-standardized)** — trimmed and mapped via `CITY_MAP` |
| **Inconsistent payment** | `T0XXX`, `' credit card '` (whitespace & lowercase) | `payment_method = Credit Card`, `quality_status = VALID` | **Cleaned (Auto-standardized)** — trimmed and mapped via `PAYMENT_MAP` |
| **Missing optional field** | `T0XXX`, `city = ''`, `payment_method = Cash` | `city = ''`, `quality_status = WARNING`, `quality_note = Missing optional city` | **Cleaned (Retained + Flagged)** — optional null preserved without imputation |
| **Exact duplicate copy** | Two identical rows for same `order_id` (`Monitor`, qty `1`) | First occurrence retained in `cleaned_sales.csv`; second omitted | **Excluded Duplicate** — logged in `Row audit` with `retained_source_row` |
| **Conflicting duplicate** | Same `order_id` with `quantity = 4` vs `quantity = 5` | Both raw rows exported with `quality_status = ERROR`, `Conflicting duplicate` | **Investigation** — entire group quarantined to prevent arbitrary winner selection |
| **Invalid calendar date** | `T0XXX`, `date = 2026-02-30` (non-existent date) | Raw value `2026-02-30` preserved; `quality_status = ERROR`, `Invalid date` | **Investigation** — rejected by strict calendar parsing |
| **Invalid numerical value** | `T0XXX`, `quantity = -2` / `1.5`, `unit_price = 0`, or `discount = 125` | Original raw value preserved; `quality_status = ERROR` with specific rule note | **Investigation** — never clamped, abs-converted, or imputed |
| **Statistical outlier (MAD)** | `T0XXX`, `Accessories`, `quantity = 50` ($M_i = 32.38$) | Retained as `quantity = 50`, `quality_status = WARNING`, `Potential quantity outlier (MAD)` | **Cleaned (Retained + Flagged)** — kept for business verification against receipts |

### Raw Numeric Profile (Pre-Cleaning, Parseable Values Only)

| Column | Parseable Count | Mean | Std Dev | Min | 25% | Median (50%) | 75% | Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `quantity` | 124 | 2.375 | 4.468 | -2.0 | 1.0 | 2.0 | 3.0 | 50.0 |
| `unit_price` | 124 | 3,637,702 | 3,659,602 | 0.0 | 250,000 | 2,200,000 | 7,500,000 | 12,000,000 |
| `discount` | 124 | 9.073 | 12.805 | 0.0 | 0.0 | 5.0 | 15.0 | 125.0 |

*Key anomalies detected in raw data:* negative quantity (`-2.0`), non-integer quantity (`1.5`), zero unit price (`0.0`), discount above 100% (`125.0`), invalid dates (`invalid`, `2026-02-30`), and a high-quantity order (`50`).

### Category-Level Statistical Anomaly Detection (108 Cleaned Records)

| Category | Variable | Sample Size ($n$) | Median | MAD | IQR | Method | Flagged |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Accessories | `quantity` | 35 | 2.0 | 1.0 | 1.5 | MAD | **1** |
| Accessories | `unit_price` | 35 | 200,000.0 | 50,000.0 | 100,000.0 | MAD | **5** |
| Laptop | `quantity` | 36 | 2.0 | 1.0 | 2.0 | MAD | 0 |
| Laptop | `unit_price` | 36 | 8,000,000.0 | 1,500,000.0 | 2,000,000.0 | MAD | 0 |
| Monitor | `quantity` | 37 | 2.0 | 1.0 | 1.0 | MAD | 0 |
| Monitor | `unit_price` | 37 | 2,200,000.0 | 300,000.0 | 300,000.0 | MAD | 0 |

*Interpretation:* All 6 category-variable pairs met `MIN_GROUP_SIZE >= 10` and had `MAD > 0`, so the primary MAD estimator was used across all groups without requiring the IQR fallback. Six `Accessories` records (1 quantity outlier, 5 unit-price outliers) exceeded $|M_i| > 3.5$ and were retained with `WARNING` notes for business verification.

---

## Visualizations

![Source record disposition and missing fields comparison chart](docs/images/data_quality_summary.png)

*Figure 1: Data quality summary generated directly by the notebook (`180 DPI`). Left: Mutually exclusive partition of the 125 source records into 108 Cleaned, 14 Investigation, and 3 Excluded duplicate copies. Right: Comparison of missing-cell counts by column between the raw source (125 rows) and cleaned dataset (108 rows), confirming zero missing values across all 7 required columns and preserved optional nulls in `city` and `payment_method`.*

---

## Output and Deliverables

Every successful run generates four artifacts in `output/` (or a timestamped `output/run_<timestamp>/` folder):

1. **`cleaned_sales.csv`** — Ready-to-analyze UTF-8 CSV containing the 108 validated transactions with the 9 canonical columns plus `quality_status` (`VALID` or `WARNING`) and `quality_note`.
2. **`investigation_records.csv`** — Quarantined UTF-8 CSV containing the 14 non-compliant or conflicting records with their **original unmodified raw values**, `quality_status = ERROR`, and pipe-delimited `quality_note` reasons.
3. **`transformation_summary.xlsx`** — Multi-sheet Excel audit workbook with frozen headers, autofilters, auto-fitted column widths, and formula/URL interpretation disabled. Contains **15 sheets**:
   - `Summary`, `Acceptance checks`, `Row audit`, `Cell changes`, `Duplicate groups`, `Rule violations`, `Anomaly methods`, `Anomaly flags`, `Profile before`, `Profile after`, `Numeric before`, `Numeric after`, `Categories before`, `Categories after`, `Schema mapping`.
4. **`data_quality_report.pdf`** — 3-page A4 executive quality assessment report containing run status, KPI table, embedded visual chart, acceptance check outcomes, rule violation breakdown, anomaly detection table, methodology notes, and source SHA-256 hash.

*Failure mode:* If any of the 10 acceptance checks fail, CSV and Excel outputs are prefixed with `provisional_`, the PDF is named `diagnostic_report.pdf` with a critical warning banner, and the notebook raises a `RuntimeError`.

---

## Testing and Validation

### Automated In-Notebook Acceptance Checks
Validation is executed automatically in **Section 7 (`7. Audit trail, reconciliation and independent validation`)** on the reloaded CSV output. All 10 checks passed on the sample dataset:

| # | Acceptance Check | Result | Severity |
| :---: | :--- | :---: | :---: |
| 1 | Source unchanged (SHA-256 re-verification) | `PASS` | `INFO` |
| 2 | All source rows accounted once (`108 + 14 + 3 = 125`) | `PASS` | `INFO` |
| 3 | Unique non-missing cleaned `order_id`s | `PASS` | `INFO` |
| 4 | Zero cleaned business-rule violations (post-CSV reload) | `PASS` | `INFO` |
| 5 | No conflicting `order_id` in cleaned dataset | `PASS` | `INFO` |
| 6 | All retained rows have unique audit disposition | `PASS` | `INFO` |
| 7 | No financial imputation or value change (`Decimal` check) | `PASS` | `INFO` |
| 8 | Export row counts match classification | `PASS` | `INFO` |
| 9 | Optional nulls and anomalies properly flagged | `PASS` | `INFO` |
| 10 | Non-empty usable cleaned dataset | `PASS` | `INFO` |

### Manual Analyst Review Checklist
As documented in **Section 9 (`9. Analyst review`)**, before releasing deliverables to stakeholders, analysts should manually:
- Review `investigation_records.csv` and `Anomaly flags` against authoritative ERP/POS records.
- Import CSV identifier/text columns explicitly as text when opening in spreadsheet software to preserve leading zeroes.

*Note: There is currently no standalone `pytest` unit test suite outside the notebook.*

---

## Limitations

- **Validated subset is not total revenue:** While 14 records remain quarantined in `investigation_records.csv`, `cleaned_sales.csv` represents the validated subset and must not be treated as complete sales totals.
- **Non-exhaustive reference vocabularies:** `CITY_MAP` (5 cities) and `PAYMENT_MAP` (4 methods) normalize known formatting variants but do not act as an authoritative master list; unseen valid labels pass through unchanged.
- **Configurable statistical heuristics:** `MAD_THRESHOLD = 3.5`, `IQR_MULTIPLIER = 1.5`, and `MIN_GROUP_SIZE = 10` are design choices rather than domain-calibrated business rules.
- **No external referential integrity checks:** `customer_id` and `order_id` are validated for presence and uniqueness, not cross-checked against an external CRM or product catalog.
- **Pre-ingestion Excel coercion:** If an `.xlsx`/`.xls` source already stored numeric IDs without leading zeroes prior to ingestion, the notebook cannot recover the lost formatting.

---

## Future Improvements

The following enhancements are **planned/recommended** and not yet implemented in the current notebook:
- Extract core validation, deduplication, and anomaly detection logic into a modular Python package (`src/`) with a CLI entry point (`argparse` / `typer`).
- Add a `pytest` unit and regression test suite covering edge cases (malformed CSVs, empty files, conflicting duplicates, zero-MAD IQR fallback, and failure-mode provisional exports).
- Add a `requirements.txt` or `pyproject.toml` with pinned dependency versions for deterministic environment builds.
- Externalize schema rules, allowed vocabularies, and statistical thresholds into a YAML/JSON configuration file.

---

## Author

**Irham Kurnia Putra**  
GitHub: [https://github.com/HMNTR](https://github.com/HMNTR)

---

## License

No license file is currently included in this repository. Please contact the author regarding permissions or reuse until a license is formally added.
