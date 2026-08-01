# 🧹 Data Cleaning & Reporting Automation

**An end-to-end Python pipeline that turns messy, real-world data into a polished Excel dashboard and a stakeholder-ready PDF report — fully automated, one command.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.x-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/status-active-success)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 Overview

Every analytics workflow starts the same way: a messy CSV full of missing values, duplicate rows, inconsistent formatting, and outliers. This project automates that entire journey —

```
Raw, messy data  →  Automated cleaning engine  →  Excel dashboard + PDF report
```

No manual spreadsheet wrangling. No copy-pasting into PowerPoint. Run one script and get analysis-ready data plus two shareable reports.

## ✨ Key Features

| Category | What it does |
|---|---|
| 🧼 **Missing Value Handling** | Auto-detects missing data and imputes intelligently — median for numeric fields, mode for categorical fields, row-drop for broken IDs (fully configurable) |
| 🧬 **Duplicate Removal** | Detects and removes exact & key-based duplicate records |
| 🔤 **Inconsistent Data Fixes** | Normalizes column names, trims whitespace, fixes inconsistent casing (`"north"`, `"NORTH "`, `"North"` → `"North"`) |
| 📅 **Multi-format Date Parsing** | Understands `2024-01-05`, `05/01/2024`, `05-Jan-2024` in the same column and standardizes them |
| 📊 **Outlier Detection** | IQR-based outlier detection with capping (keeps data volume, removes distortion) |
| 📈 **Automated Excel Report** | Multi-sheet workbook — Executive Summary, Cleaned Data, Pivot Summary, Monthly Trend — with **native Excel charts** |
| 📄 **Automated PDF Report** | 5-page visual summary: KPIs, missing-data audit, revenue breakdowns, trend lines, correlation heatmap |
| 📝 **Full Audit Trail** | Every cleaning step is logged (before/after counts) and shipped inside the report for transparency |
| ⚙️ **One-command Automation** | `python src/main.py` runs the entire pipeline — perfect for cron / Task Scheduler / Airflow |

## 🏗️ Architecture

```
┌──────────────────┐     ┌────────────────────┐     ┌──────────────────────┐
│  raw_sales_data   │ --> │    DataCleaner      │ --> │   clean_sales_data   │
│  (messy CSV)      │     │  (src/data_cleaner)  │     │       .csv           │
└──────────────────┘     └────────────────────┘     └──────────┬────────────┘
                                                                  │
                                          ┌───────────────────────┴───────────────────────┐
                                          ▼                                                 ▼
                              ┌──────────────────────┐                       ┌──────────────────────┐
                              │  report_generator.py  │                       │  report_generator.py  │
                              │   build_excel_report   │                       │    build_pdf_report    │
                              └──────────┬───────────┘                       └──────────┬───────────┘
                                          ▼                                               ▼
                              reports/sales_report.xlsx                    reports/sales_report_summary.pdf
```

## 📂 Project Structure

```
data-cleaning-automation/
├── data/
│   ├── raw/                     # Input: messy source data
│   │   └── raw_sales_data.csv
│   └── processed/                # Output: cleaned data
│       └── clean_sales_data.csv
├── reports/                      # Output: generated reports
│   ├── sales_report.xlsx
│   └── sales_report_summary.pdf
├── src/
│   ├── generate_sample_data.py   # Creates the demo messy dataset
│   ├── data_cleaner.py           # DataCleaner class — the cleaning engine
│   ├── report_generator.py       # Excel + PDF report builders
│   └── main.py                   # CLI entrypoint — runs everything
├── requirements.txt
└── README.md
```

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/data-cleaning-automation.git
cd data-cleaning-automation

# 2. Install dependencies
pip install -r requirements.txt

# 3. (Optional) Generate a fresh demo dataset
python src/generate_sample_data.py

# 4. Run the full pipeline
python src/main.py
```

**Output:**
```
============================================================
PIPELINE SUMMARY
============================================================
Raw rows        : 2060
Cleaned rows    : 1924
Rows removed    : 136
Clean CSV       : data/processed/clean_sales_data.csv
Excel Report    : reports/sales_report.xlsx
PDF Report      : reports/sales_report_summary.pdf
Time taken      : 1.24s
============================================================
```

### Run it on your own data

```bash
python src/main.py --input path/to/your_data.csv --outdir reports/
```

> The pipeline currently assumes an `Order_ID / Customer_ID / Order_Date / Region / Category / Payment_Method / Unit_Price / Quantity / Revenue`-style sales schema. Swap the column list in `main.py`'s `DataCleaner` chain to adapt it to a different dataset — the `DataCleaner` class itself is fully generic and reusable for any tabular data.

## 🧠 How the Cleaning Engine Works

`DataCleaner` is built as a chainable pipeline so each step is transparent and independently testable:

```python
cleaner = (
    DataCleaner(raw_df)
    .normalize_columns()                       # snake_case, trimmed headers
    .standardize_text()                        # trim + title-case categorical text
    .parse_dates(["order_date"])                # multi-format date parsing
    .handle_missing_values(strategy="auto")     # smart imputation
    .remove_duplicates(subset=["order_id"])     # de-dupe on business key
    .add_derived_columns()                      # recompute revenue = price × qty
    .cap_outliers_iqr(["revenue", "unit_price"])# IQR outlier capping
)

clean_df = cleaner.get_clean_data()
audit    = cleaner.get_audit_report()           # full before/after log
```

Every step logs exactly what changed, so the final report includes a **Cleaning Log** sheet — nothing happens silently.

## 📊 Sample Report Contents

**Excel Workbook ([sales_report.xlsx](reports/sales_report.xlsx))**
- `Executive Summary` — KPIs + native bar chart of revenue by category
- `Cleaned Data` — full cleaned dataset
- `Pivot Summary` — revenue / avg order value / order count by region × category
- `Monthly Trend` — resampled monthly revenue with a native line chart
- `Cleaning Log` — every transformation applied, with before/after counts

**PDF Report ([sales_report_summary.pdf](reports/sales_report_summary.pdf))**
1. Cover page with KPI tiles + list of cleaning steps applied
2. Missing-data audit (before vs. after, side by side)
3. Revenue by category & region
4. Monthly revenue trend
5. Payment method split + correlation heatmap

## 🔧 Tech Stack

- **Python 3.10+**
- **pandas / numpy** — data manipulation & cleaning
- **matplotlib / seaborn** — visualization
- **openpyxl** — native Excel report generation with charts

## 🗺️ Roadmap / Ideas for Extension

- [ ] Power BI `.pbix` template connecting directly to `clean_sales_data.csv`
- [ ] Email the generated reports automatically (SMTP / Outlook API)
- [ ] Great Expectations–style data validation rules before cleaning
- [ ] Streamlit dashboard for interactive exploration
- [ ] Dockerfile for one-command containerized runs
- [ ] GitHub Actions workflow to run the pipeline on a schedule and commit fresh reports

## 📚 What This Project Demonstrates

- Data preprocessing fundamentals: missing values, duplicates, standardization, outliers
- Building reusable, chainable, class-based data pipelines (not one-off scripts)
- Automated multi-format reporting (Excel + PDF) driven entirely by code
- Workflow automation thinking — designed to be scheduled and run unattended
- Clean logging & auditability for real-world data trust

## 📄 License

MIT License — free to use, modify, and build on.

---

*Built as a portfolio project to demonstrate data preprocessing, automation, and reporting efficiency.*
