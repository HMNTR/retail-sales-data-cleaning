# Retail Sales Data Cleaning & Quality Audit Pipeline

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.1.2-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2.4.6-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![ReportLab](https://img.shields.io/badge/ReportLab-5.2.0-2B579A)
![XlsxWriter](https://img.shields.io/badge/XlsxWriter-3.3.7-217346)

An auditable, non-destructive Python data cleaning and quality validation pipeline for retail transaction exports (`.csv`, `.xlsx`, `.xls`). Built as an **independent portfolio case study** simulating a real-world freelance data-cleaning engagement (not paid client work), demonstrating deterministic schema enforcement, exact-precision financial parsing, duplicate reconciliation, category-level MAD outlier detection, and automated stakeholder-ready reporting.

---

## Project Highlights

| Metric | Verified Result |
| :--- | :--- |
| **Raw transactions** | `125` records (`9` columns, `2026-01-01` to `2026-03-30`) |
| **Cleaned records** | `108` (`86.4%` retention; `100` `VALID`, `8` `WARNING`) |
| **Investigation records** | `14` (`11.2%`; quarantined with unmodified raw values) |
| **Excluded records** | `3` (`2.4%`; exact duplicate copies after normalization) |
| **Data reconciliation** | `100%` (`108 + 14 + 3 = 125`, zero silent row loss) |
| **Automated validation checks** | `10 / 10 PASSED` — Run Status: `PASSED WITH WARNINGS` |

![Source record disposition and missing fields comparison chart](docs/images/data_quality_summary.png)

*Figure 1: Data quality summary generated directly by the notebook (`180 DPI`). Left: Mutually exclusive partition of the 125 input records into 108 Cleaned, 14 Investigation, and 3 Excluded duplicate copies. Right: Missing-cell counts before (`Source`, 125 rows) and after (`Cleaned`, 108 rows), confirming zero missing values across all 7 required columns and preserved optional nulls in `city` and `payment_method`.*

### Verified Sample Deliverables

Inspect the actual non-sensitive demonstration outputs generated from a fresh isolated Python run:
- [`sample_outputs/cleaned_sales.csv`](sample_outputs/cleaned_sales.csv) — 108 validated transactions (`11` columns including `quality_status` and `quality_note`).
- [`sample_outputs/investigation_records.csv`](sample_outputs/investigation_records.csv) — 14 quarantined records with unmodified raw values and `ERROR` diagnostics.
- [`sample_outputs/transformation_summary.xlsx`](sample_outputs/transformation_summary.xlsx) — 15-sheet Excel audit workbook with row/cell traceability and formula-injection protection.
- [`sample_outputs/data_quality_report.pdf`](sample_outputs/data_quality_report.pdf) — 3-page A4 executive data quality assessment report with embedded visuals and source SHA-256 hash.

---

## Overview & Business Problem

Raw retail sales exports from point-of-sale systems and regional spreadsheets commonly contain mixed date formats (`YYYY-MM-DD` vs. `DD/MM/YYYY`), whitespace and casing inconsistencies, invalid calendar dates (e.g., `2026-02-30`), negative or fractional quantities, zero unit prices, discounts exceeding 100%, and repeated `order_id` entries that may be harmless duplicates or conflicting orders.

Naively dropping malformed rows or imputing missing financial values corrupts downstream revenue reporting and destroys auditability. Implemented in [`retail_sales_cleaning.ipynb`](retail_sales_cleaning.ipynb), this pipeline solves these issues for **data analysts, analytics engineers, and finance/operations reviewers** by:
- Enforcing strict schema and business-rule gates before analysis.
- Preserving exact monetary decimals via `decimal.Decimal` with **zero financial imputation**.
- Separating clean data, excluded exact copies, and quarantined investigation rows with 1:1 row reconciliation.
- Flagging statistical outliers without deleting potentially legitimate bulk orders.
- Verifying the serialized CSV output against 10 automated acceptance checks before releasing deliverables.

---

## Key Features

- **Immutable source & run isolation:** Computes and re-verifies the input file's SHA-256 digest; subsequent runs automatically write to timestamped `output/run_<timestamp>/` folders without overwriting previous outputs.
- **Pre-pandas schema validation:** Checks raw headers before `pandas` can auto-rename duplicate columns, normalizes space/case header aliases, validates row field counts, and isolates extra columns.
- **Exact financial parsing & cell-level logging:** Uses `decimal.Decimal` for `quantity`, `unit_price`, and `discount` and records every formatting edit (`before` → `after`) in the audit workbook.
- **Two-tier duplicate classification:** Deduplicates exact copies (after approved normalization) while quarantining entire conflicting `order_id` groups.
- **Category-level MAD anomaly detection:** Flags outliers per product category using Modified Z-Score (MAD) with automatic IQR fallback and explicit documentation of small-sample or zero-dispersion limitations.
- **Fail-safe post-serialization validation:** Reloads `cleaned_sales.csv` in memory and runs 10 acceptance checks; if any critical check fails, outputs are prefixed with `provisional_`, a `diagnostic_report.pdf` is written, and execution halts with a `RuntimeError`.
- **Spreadsheet security hardening:** Exports Excel audit sheets via `xlsxwriter` with `strings_to_formulas=False` and `strings_to_urls=False` to prevent formula/URL injection from untrusted input text.

---

## Technology Stack

| Technology | Verified Version | Purpose |
| :--- | :---: | :--- |
| **Python** | `3.11.15` (`3.11+` required) | Core runtime (pinned `pandas 3.1.2`, `numpy 2.4.6`, `matplotlib 3.11.2`, `ipykernel 7.4.0`, `nbconvert 7.18.0` require Python `3.11+`) |
| **pandas** | `3.1.2` | Tabular profiling, grouping, transformation, and CSV/Excel I/O |
| **NumPy** | `2.4.6` | Numerical arrays, finiteness checks, and summary profiling |
| **matplotlib** | `3.11.2` | Generation of embedded data quality charts (`180 DPI` PNG) |
| **ReportLab** | `5.2.0` | Multi-page A4 executive PDF report generation |
| **XlsxWriter** | `3.3.7` | 15-sheet formatted Excel audit workbook export with formula-injection protection |
| **openpyxl** | `3.1.5` | Optional `.xlsx` input reading |
| **xlrd** | `2.0.2` | Optional legacy `.xls` input reading |
| **Jupyter / nbconvert** | `1.1.1` / `7.18.0` | Interactive and headless notebook execution |

*All versions above are verified from a fresh isolated virtual environment and pinned in [`requirements.txt`](requirements.txt).*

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
├── retail_sales_cleaning.ipynb          # Main end-to-end cleaning, validation, and reporting notebook
├── dirty_sales_freelance_stage3.csv     # Simulated retail sales input dataset (125 records x 9 columns)
├── requirements.txt                     # Pinned, verified Python dependencies
├── .gitignore                           # Excludes venvs, caches, runtime output/, temp files, and secrets
├── README.md                            # Project documentation
├── docs/
│   └── images/
│       └── data_quality_summary.png     # Extracted visual summary chart (180 DPI)
└── sample_outputs/                      # Verified non-sensitive demonstration deliverables
    ├── cleaned_sales.csv
    ├── investigation_records.csv
    ├── transformation_summary.xlsx
    └── data_quality_report.pdf
```

*Runtime runs write to `output/` (gitignored) so `sample_outputs/` stays clean and reproducible.*

---

## Dataset Description

[`dirty_sales_freelance_stage3.csv`](dirty_sales_freelance_stage3.csv) is a **simulated retail sales dataset** (`125` records × `9` columns, valid dates `2026-01-01` to `2026-03-30`, `SHA-256: 746b7ab4d5abf41a9f25382cd9c57e952ca20d9e4d087669fd0fc1f7af3b5741`) containing no real customer PII or confidential business data.

| Column | Requirement | Expected Format | Validation & Normalization Rules | Raw Missing | Raw Distinct |
| :--- | :---: | :--- | :--- | :---: | :---: |
| `order_id` | Required | String (text ID) | Preserves case and leading zeroes; non-missing and unique in cleaned output | 0 (0.0%) | 120 |
| `date` | Required | ISO Date (`YYYY-MM-DD`) | Parses native Excel dates, `YYYY-MM-DD`, or `DD/MM/YYYY`; strict calendar check | 0 (0.0%) | 72 |
| `customer_id` | Required | String (text ID) | Preserves case and leading zeroes; non-missing | 0 (0.0%) | 40 |
| `category` | Required | Categorical | Case-insensitive match to `Laptop`, `Monitor`, `Accessories` | 1 (0.8%) | 6 |
| `quantity` | Required | Positive Integer (`Decimal`) | Finite decimal, `quantity > 0`, exact integer (`q == q.to_integral_value()`) | 1 (0.8%) | 8 |
| `unit_price` | Required | Positive Number (`Decimal`) | Finite decimal, `unit_price > 0`; no rounding or imputation | 1 (0.8%) | 16 |
| `discount` | Required | Percentage (`Decimal`) | Finite decimal, `0 <= discount <= 100` | 1 (0.8%) | 6 |
| `city` | Optional | Categorical | Case-insensitive normalization (`Jakarta`, `Bandung`, `Semarang`, `Surabaya`, `Yogyakarta`); nulls retained with `WARNING` | 1 (0.8%) | 9 |
| `payment_method` | Optional | Categorical | Case-insensitive normalization (`Cash`, `Credit Card`, `Bank Transfer`, `E-Wallet`); nulls retained with `WARNING` | 1 (0.8%) | 7 |

---

## Methodology & Record Disposition Policy

1. **Ingestion & Schema Validation:** Reads raw CSV (`csv.reader(..., strict=True)`, UTF-8 BOM safe) or Excel (`header=None, dtype=object, keep_default_na=False`) before pandas type inference. Logical `source_row` indices start at `2` (header = row `1`) for direct spreadsheet traceability.
2. **Standardization & Rule Evaluation:** Trims whitespace, normalizes approved formatting variants, parses strict calendar dates to ISO-8601, and parses monetary/quantity fields with `decimal.Decimal`. Invalid raw values remain untouched for audit visibility.
3. **Duplicate Reconciliation:** Groups non-missing `order_id`s after formatting normalization. Identical canonical copies retain the first occurrence and log subsequent copies as `EXCLUDED_DUPLICATE`; conflicting canonical groups quarantine **all** occurrences as `Conflicting duplicate`.
4. **Statistical Anomaly Detection:** Applied to valid, deduplicated records grouped by `category` for `quantity` and `unit_price`:
   - **Primary — Modified Z-Score (MAD)** when $n \ge 10$ (`MIN_GROUP_SIZE`) and $\text{MAD} > 0$:
     $$\text{MAD} = \operatorname{median}\left(|x_i - \tilde{x}|\right), \qquad M_i = \frac{0.6745 \cdot (x_i - \tilde{x})}{\text{MAD}}$$
     Flagged when $|M_i| > 3.5$ (`MAD_THRESHOLD`).
   - **Fallback — Interquartile Range (IQR)** when $\text{MAD} = 0$ and $\text{IQR} = Q_3 - Q_1 > 0$:
     $$x_i < Q_1 - 1.5 \cdot \text{IQR} \quad \text{or} \quad x_i > Q_3 + 1.5 \cdot \text{IQR}$$
5. **Post-Serialization Reconciliation:** Reloads the serialized CSV text in memory, re-validates all business rules, and asserts 10 acceptance checks before writing final artifacts.

### Record Disposition Policy (Integrity Without Unnecessary Deletion)

| Disposition Category | Scope | Verified Count | Integrity Safeguard |
| :--- | :--- | :---: | :--- |
| **Automatically corrected records** | Valid rows with unambiguous formatting issues (`DD/MM/YYYY` dates, whitespace/case variants in `category`, `city`, `payment_method`) | `17` rows (`17` cell edits) | Deterministic, non-financial edits only; every change logged in `Cell changes` (`before` → `after`). |
| **Records retained without modification** | Valid rows requiring zero cell edits (`85` `VALID`; `6` `WARNING` for optional nulls or MAD outliers) | `91` rows | Preserves clean source records untouched; outliers and optional nulls are flagged, never silently dropped or imputed. |
| **Records excluded from analysis** | Exact duplicate copies across all 9 canonical fields after normalization (`T0061`, `T0008`, `T0031`) | `3` rows | Prevents double-counting while linking each excluded copy to its `retained_source_row` in `Row audit`. |
| **Records flagged for manual investigation** | Missing required fields, invalid dates/numbers, and all rows in conflicting `order_id` groups | `14` rows | Quarantined in `investigation_records.csv` with **unmodified raw values** and `ERROR` reasons for source-system verification. |

*Two of the 17 automatically standardized rows also triggered MAD unit-price outlier warnings (`17 + 91 = 108` cleaned records: `100` `VALID`, `8` `WARNING`).*

---

## Verified Results & Evaluation

### Data Quality Summary (Before vs. After)

| Quality Dimension | Before Cleaning (Raw) | After Cleaning (Cleaned Output) | Improvement / Outcome |
| :--- | :---: | :---: | :--- |
| **Total records** | `125` | `108` (`86.4%`) | `100%` reconciled (`108` cleaned + `14` investigation + `3` excluded) |
| **Missing cells (total)** | `6` across 6 columns | `2` across 2 optional columns | `66.7%` reduction; `0` missing values across all 7 required columns |
| **Exact duplicate copies** | `3` copies | `0` duplicates | `100%` deduplicated with `retained_source_row` lineage |
| **Conflicting duplicate groups** | `2` groups (`4` rows) | `0` conflicts | Entire conflicting groups (`T0021`, `T0081`) isolated for review |
| **Invalid domain values** | `6` rows (2 dates, 2 qty, 1 price, 1 discount) | `0` violations | `100%` business-rule compliance re-verified after CSV reload |
| **Formatting inconsistencies** | `17` cells across `17` rows | `0` inconsistencies | `5` dates, `5` categories, `4` cities, `3` payment methods standardized |
| **Flagged records (`WARNING`)** | — | `8` rows (`7.4%` of cleaned) | `6` MAD outliers + `2` missing optional fields retained for review |

### Anonymized Before-and-After Examples

Drawn directly from `dirty_sales_freelance_stage3.csv` with identifiers masked (`T0XXX` / `C0XX`):

| Issue Type | Raw Input (Before) | Output Representation (After) | Disposition & Action |
| :--- | :--- | :--- | :--- |
| **Mixed date format** | `T0XXX`, `07/02/2026`, `Accessories`, qty `1` | `date = 2026-02-07`, `VALID` | **Cleaned (Auto-standardized)** — converted `DD/MM/YYYY` to ISO-8601 |
| **Inconsistent category** | `T0XXX`, `' laptop '` | `category = Laptop`, `VALID` | **Cleaned (Auto-standardized)** — trimmed & mapped via `CATEGORY_MAP` |
| **Inconsistent city** | `T0XXX`, `'SEMARANG '` | `city = Semarang`, `VALID` | **Cleaned (Auto-standardized)** — trimmed & mapped via `CITY_MAP` |
| **Inconsistent payment** | `T0XXX`, `' credit card '` | `payment_method = Credit Card`, `VALID` | **Cleaned (Auto-standardized)** — trimmed & mapped via `PAYMENT_MAP` |
| **Missing optional field** | `T0XXX`, `city = ''`, `Cash` | `city = ''`, `WARNING`, `Missing optional city` | **Cleaned (Retained + Flagged)** — preserved without imputation |
| **Exact duplicate copy** | Identical pair for same `order_id` (`Monitor`, qty `1`) | First row retained; copy omitted | **Excluded Duplicate** — logged with `retained_source_row` |
| **Conflicting duplicate** | Same `order_id` with `quantity = 4` vs. `5` | Both raw rows exported with `ERROR` | **Investigation** — entire group quarantined |
| **Invalid calendar date** | `T0XXX`, `date = 2026-02-30` | Raw value preserved; `ERROR`, `Invalid date` | **Investigation** — rejected by strict calendar parsing |
| **Invalid numeric value** | `quantity = -2` / `1.5`, `unit_price = 0`, `discount = 125` | Raw value preserved; `ERROR` + rule note | **Investigation** — never clamped or imputed |
| **Statistical outlier (MAD)** | `T0XXX`, `Accessories`, `quantity = 50` ($M_i = 32.38$) | Retained as `50`, `WARNING`, `Potential quantity outlier (MAD)` | **Cleaned (Retained + Flagged)** — kept for receipt verification |

### Raw Numeric Profile & Category-Level MAD Anomaly Detection

**Pre-cleaning numeric summary (124 parseable values per column):**
- `quantity`: mean `2.375`, std `4.468`, min `-2.0`, median `2.0`, max `50.0`
- `unit_price`: mean `3,637,702`, std `3,659,602`, min `0.0`, median `2,200,000`, max `12,000,000`
- `discount`: mean `9.073`, std `12.805`, min `0.0`, median `5.0`, max `125.0`

**Category-level MAD results (108 cleaned records — all 6 groups met $n \ge 10$ and $\text{MAD} > 0$):**

| Category | Variable | $n$ | Median | MAD | IQR | Method | Flagged |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Accessories | `quantity` | 35 | 2.0 | 1.0 | 1.5 | MAD | **1** |
| Accessories | `unit_price` | 35 | 200,000.0 | 50,000.0 | 100,000.0 | MAD | **5** |
| Laptop | `quantity` | 36 | 2.0 | 1.0 | 2.0 | MAD | 0 |
| Laptop | `unit_price` | 36 | 8,000,000.0 | 1,500,000.0 | 2,000,000.0 | MAD | 0 |
| Monitor | `quantity` | 37 | 2.0 | 1.0 | 1.0 | MAD | 0 |
| Monitor | `unit_price` | 37 | 2,200,000.0 | 300,000.0 | 300,000.0 | MAD | 0 |

---

## Installation and Setup

### Prerequisites
- Python `3.11+` (verified on Python `3.11.15`; pinned `pandas==3.1.2`, `numpy==2.4.6`, `matplotlib==3.11.2`, `ipykernel==7.4.0`, and `nbconvert==7.18.0` require Python `3.11+`)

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

### 3. Install Verified Dependencies
```bash
pip install -r requirements.txt
```

---

## How to Run

### Option A — Interactive Jupyter Notebook
```bash
jupyter notebook retail_sales_cleaning.ipynb
```
*(Optional)* Update parameters in **Cell 1 (`1. Configuration and agreed rules`)**: `INPUT_PATH`, `SHEET_NAME`, `OUTPUT_DIR`, `MAD_THRESHOLD` (`3.5`), `IQR_MULTIPLIER` (`1.5`), and `MIN_GROUP_SIZE` (`10`). Then select **Kernel → Restart & Run All**.

### Option B — Headless CLI Execution
```bash
jupyter nbconvert --to notebook --execute --inplace retail_sales_cleaning.ipynb
```

Outputs are written to `output/` (or `output/run_<YYYYMMDD_HHMMSS_ffffff>/` if `output/` already contains deliverables). The 15-sheet workbook (`transformation_summary.xlsx`) includes: `Summary`, `Acceptance checks`, `Row audit`, `Cell changes`, `Duplicate groups`, `Rule violations`, `Anomaly methods`, `Anomaly flags`, `Profile before`, `Profile after`, `Numeric before`, `Numeric after`, `Categories before`, `Categories after`, and `Schema mapping`.

---

## Testing and Validation

### Automated In-Notebook Validation & Regression Tests
- **Missing-value & category regression tests (Section 4):** Automatically asserts consistent missing-value handling across `None`, `np.nan`, `pd.NA`, empty strings (`""`), whitespace-only strings (`"   "`), unsupported categories, and valid categories/variants across `category`, `date`, `quantity`, `unit_price`, and `discount` (28 assertions total).
- **Post-serialization acceptance checks (`10 / 10 PASSED`, Section 7):** Executed automatically on the reloaded CSV output:
1. `Source unchanged` (SHA-256 re-verification)
2. `All source rows accounted once` (`108 + 14 + 3 = 125`)
3. `Unique nonmissing cleaned IDs`
4. `Zero cleaned business-rule violations` (re-checked after CSV reload)
5. `No conflicting ID in cleaned`
6. `All retained rows have audit disposition`
7. `No financial imputation or value change` (exact `Decimal` equality)
8. `Export row counts match classification`
9. `Optional nulls and anomalies flagged`
10. `Nonempty usable cleaned dataset`

### Manual Analyst Review
As documented in **Section 9**, analysts should manually reconcile `investigation_records.csv` and `Anomaly flags` against authoritative ERP/POS records, and import CSV ID/text columns as text in spreadsheet software to preserve leading zeroes. *(No standalone `pytest` suite is currently included.)*

---

## Limitations

- **Validated subset ≠ total sales:** While 14 records remain quarantined in `investigation_records.csv`, `cleaned_sales.csv` represents the validated subset only.
- **Non-exhaustive reference maps:** `CITY_MAP` and `PAYMENT_MAP` normalize known formatting variants rather than acting as an authoritative master list.
- **Configurable statistical heuristics:** `MAD_THRESHOLD = 3.5`, `IQR_MULTIPLIER = 1.5`, and `MIN_GROUP_SIZE = 10` are design choices, not domain-calibrated business rules.
- **No external referential integrity:** IDs are validated for presence and uniqueness, not cross-checked against an external CRM or product catalog.
- **Pre-ingestion Excel formatting loss:** Leading zeroes already stripped by Excel numeric storage prior to ingestion cannot be recovered.

## Future Improvements *(Planned — Not Yet Implemented)*

- Extract core validation, deduplication, and anomaly detection logic into a modular Python package (`src/`) with a CLI entry point.
- Add a standalone `pytest` unit and regression test suite covering edge cases and failure-mode provisional exports.
- Externalize schema rules, vocabularies, and statistical thresholds into a YAML/JSON configuration file.

---

## Author

**Irham Kurnia Putra**  
GitHub: [https://github.com/HMNTR](https://github.com/HMNTR)

## License

No license file is currently included in this repository. Please contact the author regarding permissions or reuse until a license is formally added.
