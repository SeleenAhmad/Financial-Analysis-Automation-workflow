# Automated Financial Data Quality & Analysis Pipeline

An end-to-end **n8n** workflow that reads raw financial transactions from Google Sheets, cleans and validates them, routes every record to *Accepted*, *Review* or *Quarantine*, and writes decision-ready summaries back to Google Sheets, on a daily schedule and without duplicating rows on re-runs.

**Stack:** n8n · Google Sheets · JavaScript (Code nodes) · built-in IF / Set nodes

---

## Why this project

Raw finance exports are rarely analysis-ready. The sample dataset here (2,000 transactions) has inconsistent casing, five different date formats, duplicate IDs, missing currencies, negative and non-numeric amounts, typos in categories, and a handful of extreme values.

If these go straight into a report, the numbers look fine but are wrong. The goal was to build a pipeline that **never silently drops or silently trusts** a record: every row either enters the analysis or lands in a sheet with a stated reason.

## Architecture

```mermaid
flowchart LR
    A[Schedule Trigger<br/>daily 08:00] --> B[Read raw transactions]
    B --> C[Rename / type fields]
    C --> D[Duplicate detection]
    D --> E[Date standardisation]
    E --> F[Category & status standardisation]
    F --> G[Data validation<br/>flags + disposition]
    G --> H[Data Quality Summary]
    G --> I{Disposition}
    I -->|QUARANTINE| Q[Quarantine tab]
    I -->|REVIEW| R[Review_Transactions tab]
    I -->|ACCEPT| J{Outlier?<br/>amount > 10,000}
    J -->|yes| R
    J -->|no| K[Clean_Transactions tab]
    J -->|no| L{Status = Paid?}
    L -->|yes| M[Financial summary<br/>Monthly trend<br/>Expenses by department<br/>Income by category]
    L -->|no| N[Pending_Cancelled tab]
```

## What the pipeline does

| Stage | What it handles |
|---|---|
| **Duplicate detection** | Normalises IDs and flags every record that shares an ID with another |
| **Date standardisation** | Parses `YYYY-MM-DD`, `YYYY/MM/DD`, `DD/MM/YYYY`, `DD-MM-YYYY` and similar; flags missing or impossible dates (e.g. 30 Feb) |
| **Standardisation** | Fixes casing in transaction type, status and department; maps category variants to canonical names |
| **Validation** | Cleans amounts (thousand separators, embedded currency text), checks currency, sign and format, and attaches flags |
| **Disposition** | `ACCEPT`, `REVIEW` (usable but questionable) or `QUARANTINE` (amount or currency cannot be trusted) |
| **Outlier check** | Accepted rows above 10,000 are redirected to Review with reason `OUTLIER_AMOUNT` |
| **Analysis** | Only accepted, **Paid** transactions feed the financial summaries, per currency |
| **Run log** | One row per run in `Data_Quality_Summary` with counts of every flag raised |

Writes use *append-or-update* matched on the source `row_number`, so re-running the workflow updates rows instead of duplicating them.

## Results on the sample data

**Data quality (2,000 raw records)**

| Outcome | Records |
|---|---|
| Accepted into analysis | 1,834 |
| Review | 130 (118 rule-based + 12 outliers) |
| Quarantine | 36 |

Flags raised across the dataset include: 40 duplicate-ID records, 29 invalid dates, 9 missing dates, 6 missing IDs, 18 negative amounts, 12 invalid amounts, 6 missing amounts and 6 missing currencies.

**Financial summary (JOD, Paid and accepted transactions, outliers excluded)**

| Metric | Value |
|---|---|
| Total income | 319,553.13 |
| Total expenses | 269,784.73 |
| **Net cash flow** | **+49,768.40** |

> 99% of records are in JOD. EUR, SAR and USD rows are summarised separately and **not** converted.

## Two findings worth highlighting

**1. A validation bug that hid every expense.**
In my first version, category validation ran on all rows, but the category map only contained income categories. Every expense (Rent, Utilities, Payroll…) was flagged `Category_UNKNOWN` and sent to Review, so the report showed **Total expenses = 0**. I caught it by recomputing the totals independently from the raw data, then restricted category validation to income rows (expenses are analysed by department).

**2. Outliers can flip the story.**
Nine paid transactions between 45,000 and 250,000 JOD (the median transaction is about 277 JOD) made up 66% of expenses and 53% of income. With them included, net cash flow read **−125,231.60**; without them it is **+49,768.40**. The pipeline now routes such rows to Review instead of deleting them, so a person can confirm whether they are real or entry errors.

## Validation of the results

Totals were cross-checked against an independent recomputation of the same raw data in Python (simple rules: paid, positive amount, unique ID, currency present, valid date). EUR, SAR and USD totals matched exactly; the only difference in JOD was nine rows with non-ISO date formats, which the workflow parses correctly and the simple check did not.

## Design decisions and limitations

- **Duplicates:** all copies of a duplicated ID go to Review (including the first), so nothing is double-counted. A "keep first, review the rest" rule is a reasonable alternative.
- **Outlier threshold:** a fixed 10,000 is easy to explain and sits well above the 99th percentile (~2,600) of this dataset. It is a single value in the `OutlierCheck` node and should be tuned for other data.
- **Status:** only `Paid` transactions enter the financial summaries; Pending and Cancelled go to `Pending_Cancelled`.
- **Dates:** ambiguous formats such as `02/12/2025` are read as `DD/MM/YYYY`.
- **Currencies:** no FX conversion; totals are per currency.
- **Amounts with embedded currency text** (e.g. `USD 250`) are cleaned but sent to Review for confirmation.

## Output sheets

| Spreadsheet | Tab | Content |
|---|---|---|
| Raw data | `Clean_Transactions` | Accepted records with cleaned fields |
| Raw data | `Review_Transactions` | Records needing a human decision, with `Review_Reason` |
| Raw data | `Quarantine` | Records whose amount or currency cannot be trusted |
| Analysis | `Financial_Summary` | Income, expenses, net cash flow per currency |
| Analysis | `Monthly_Financial_Trend` | Same metrics per month and currency |
| Analysis | `Expenses_By_Department` | Expenses per department and currency |
| Analysis | `Income_By_Category` | Income per category and currency |
| Analysis | `Pending_Cancelled` | Accepted but non-paid transactions |
| Analysis | `Data_Quality_Summary` | One row per run with flag counts |

## How to run it

1. Import `Data_Analysis_workflow_FIXED.json` into n8n.
2. Connect your **Google Sheets OAuth2** credential on each Google Sheets node.
3. Point the nodes at your own raw-data and analysis spreadsheets. Each tab needs its header row (the column names are listed in the node mappings).
4. Execute once manually, then activate the schedule.

## Repository contents

```
├── Data_Analysis_workflow_FIXED.json   # n8n workflow
├── README.md
└── screenshots/                        # workflow canvas, output sheets
```

## Author

**Seleen Eshtayah**: Physics graduate moving into business intelligence and data analytics (Power BI, SQL, Python).
[LinkedIn](https://linkedin.com/in/seleen-eshtayah-670bba355) · [GitHub](https://github.com/SeleenAhmad)
