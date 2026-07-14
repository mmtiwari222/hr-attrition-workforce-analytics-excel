# HR Attrition & Workforce Analytics Dashboard (Excel)

An end-to-end Excel analytics project analyzing employee attrition, tenure, and attendance-performance patterns across a 5,000-employee workforce — data cleaning, cross-table lookups, and an executive dashboard.

## 🎯 Business Problem

Workforce data (employee master + monthly attendance) typically lives in an HRMS but rarely gets turned into a single, decision-ready view for leadership. Attrition trends, department-level cost/performance patterns, and early attendance-based risk signals usually surface only during manual quarterly reviews — by which time the business has already lost visibility (and often the employee).

## 💡 What This Solves

- **Attrition visibility** — branch- and department-wise attrition rate, computed live, instead of a manual headcount reconciliation each quarter
- **Retention diagnostics** — exit-reason breakdown and tenure-bucket distribution highlight *why* and *when* people are leaving, useful for targeting retention interventions
- **Early risk signal** — attendance-vs-performance analysis links declining attendance/late marks to performance rating, a leading indicator HR can act on before an appraisal cycle confirms it
- **Compensation sanity check** — grade-wise CTC bands and department averages make pay-band outliers visible at a glance
- **Data trust** — a `Data_Quality_Flag` layer auto-catches missing, duplicate, and logically inconsistent records (e.g. status = Active but an exit date is present) before they distort KPIs

## 📊 Project Overview

Two linked datasets, cross-referenced via INDEX/MATCH: a 5,000-row employee master and a ~44,900-row monthly attendance log — mirroring how HRMS and attendance-tracking systems are usually split in practice.

## 🗂️ Workbook Structure

| Sheet | Purpose |
|---|---|
| `README` | Project overview, methodology, assumptions |
| `Dashboard` | 5 KPI cards + 5 charts (branch attrition, department mix, tenure distribution, exit reasons, attendance-vs-performance) |
| `Summary_Analysis` | 6 formula-driven KPI tables — branch attrition, department compensation, tenure buckets, exit reasons, attendance-performance correlation, grade-wise CTC bands |
| `Cleaned_EmployeeMaster` | 5,000 rows, fully formula-driven from `Raw_EmployeeMaster` with a `Data_Quality_Flag` column |
| `Cleaned_Attendance` | ~44,900 rows, formula-driven, cross-linked to Employee Master via INDEX/MATCH |
| `Raw_EmployeeMaster` / `Raw_Attendance` | Original "as-imported" messy datasets |

## 🛠️ Key Excel Techniques Demonstrated

- **Data cleaning:** `TRIM`, `PROPER`, `VALUE`, `SUBSTITUTE` (currency stripping), custom date parsing, `IFERROR`
- **Cross-table lookups:** `INDEX`/`MATCH` to bring Department and Performance_Rating into the Attendance table (~90,000 lookups)
- **Aggregation:** `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `MAXIFS` across multiple criteria
- **Data quality control:** duplicate detection, logical-consistency checks (Active status + exit date present), format-validity flagging for non-standard month text
- **Conditional formatting:** color scales (attrition heatmap), data bars (headcount)
- **Dashboard design:** KPI cards, doughnut/bar/line charts, formula-linked, restrained color palette

## 🐛 Performance & Compatibility Bugs Found & Fixed

Working at ~600,000 formulas across 50,000 rows surfaced three real engineering problems:

1. **Unbounded lookup ranges** — an initial `XLOOKUP` searching full columns (`A:A`, 1M+ rows) across ~90,000 attendance rows made recalculation impractically slow. Fixed by bounding every lookup and criteria range to the actual data extent.
2. **O(n²) duplicate detection** — a live `COUNTIFS`-based duplicate check across 44,898 rows meant ~2 billion cell comparisons on every recalculation. Fixed by precomputing duplicate keys once during data loading (mirroring how a real ETL pipeline would dedup at ingestion, not on every report refresh) instead of recomputing them live in the sheet.
3. **Function compatibility** — `XLOOKUP` and `MAXIFS`, both newer Excel functions, failed silently when written by an automated tool without the required `_xlfn.` prefix. Replaced `XLOOKUP` with universally-supported `INDEX`/`MATCH` and corrected the `MAXIFS` prefix.

Verified post-fix: 0 errors across 599,041 formulas, full recalculation completing in seconds rather than timing out.

## 📁 Files

- `HR_Attrition_Workforce_Analytics_Dashboard.xlsx` — the workbook
- `raw_employee.csv` / `raw_attendance.csv` — source messy datasets
- `cleaned_employee.csv` / `cleaned_attendance.csv` — cleaned datasets (calculated values)

## ✅ Verification

All 599,041 formulas recalculated with 0 errors. Data_Quality_Flag distribution matches expected injected data-quality issues exactly (80 duplicates, 30 logical inconsistencies, 15 missing-data rows).

## 📸 Screenshots

### Dashboard
![Dashboard](screenshots/01_dashboard.png)

### Summary Analysis
![Summary Analysis](screenshots/02_summary_analysis.png)

### Cleaned Data (formula-driven)
![Cleaned Data](screenshots/03_cleaned_data_formulas.png)

### Raw Data (before cleaning)
![Raw Data](screenshots/04_raw_data_messy.png)

## 👤 Author

Madanmohan Tiwari — Aspiring AI-Powered Data Analyst
[LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/mmtiwari222)

`#DataAnalyst` `#Excel` `#LearningInPublic`
