
# Project 02 | Excel Insurance Business Analysis

## 1. Project Overview

This project simulates a financial and operational analysis workflow within the insurance industry, covering business and finance data reconciliation, data quality assessment, premium performance analysis, and management reporting.

The project is inspired by practical insurance finance operations and uses simulated data covering 16 districts in Shanghai from 2024 to 2025.

## 2. Business Objectives

- Verify the consistency of business and finance records.
- Identify and classify data quality exceptions.
- Monitor annual and monthly premium performance.
- Analyse business performance across insurance types and districts.
- Identify key contributors to premium growth and decline.
- Provide actionable business recommendations through a management dashboard.

## 3. Dataset

The project contains two simulated datasets:

| Dataset | Records | Description |
|---|---:|---|
| Business Data | 768 | Monthly premium records by district and insurance type |
| Finance Data | 766 | Corresponding financial records containing simulated exceptions |

The datasets cover:

- 16 districts in Shanghai
- 24 months from January 2024 to December 2025
- Motor and non-motor insurance
- Premium amounts in CNY

## 4. Tools and Skills

- Microsoft Excel / WPS Spreadsheet
- XLOOKUP and VLOOKUP
- COUNTIF, SUMIF and SUMIFS
- IF, AND and ROUND
- RANK.EQ
- Conditional Formatting
- Absolute and Relative Cell References
- Pivot Tables
- Data Reconciliation
- KPI Analysis
- Dashboard Development

## 5. Analysis Workflow

### Step 1: Data Preparation

- Organised business and finance datasets.
- Reviewed data structures and record identifiers.
- Prepared worksheets for reconciliation and analysis.

### Step 2: Data Reconciliation

- Checked duplicate and missing records.
- Matched business and finance records using XLOOKUP.
- Calculated premium differences.
- Classified reconciliation exceptions.
- Performed reverse reconciliation.
- Summarised exception counts and financial impact.

### Step 3: Business Performance Analysis

- Calculated annual and monthly premium totals.
- Analysed year-over-year (YoY) and month-over-month (MoM) growth.
- Compared motor and non-motor insurance performance.
- Calculated business shares and growth contributions.

### Step 4: Drill-down Analysis

- Identified months with declining premium performance.
- Analysed the contribution of each insurance type.
- Identified districts contributing to motor premium decline.
- Developed a dynamic Top 5 declining district ranking.

### Step 5: Dashboard and Reporting

- Developed eight KPI cards.
- Created five business and data quality charts.
- Consolidated analytical findings into a management dashboard.
- Provided business recommendations.

## 6. Key Findings

### Business Performance

| Metric | Result |
|---|---:|
| 2024 Total Premium | ¥163.45M |
| 2025 Total Premium | ¥174.91M |
| Annual Premium Growth | 7.01% |
| Motor Insurance Share | 60.93% |
| Motor Insurance YoY Growth | 6.25% |
| Non-Motor Insurance YoY Growth | 8.22% |

Motor insurance was the main contributor to the premium decline between August and October 2025.

Baoshan District recorded the largest motor premium decline, contributing 45.44% of the net decline.

### Data Quality

| Metric | Result |
|---|---:|
| Total Business Records | 768 |
| Matched Records | 748 |
| Exception Records | 20 |
| Data Match Rate | 97.40% |
| Affected Business Premium | ¥7.91M |
| Net Comparable Difference | +¥73.71K |

The net comparable difference excludes missing and duplicate records.

## 7. Business Recommendations

- Investigate declining motor insurance performance in Baoshan District.
- Review policy volumes, average premiums and renewal performance.
- Monitor monthly premium movements and business structure changes.
- Resolve outstanding reconciliation exceptions and improve data quality controls.

## 8. Dashboard Preview

[View the Complete Dashboard (PDF)](outputs/dashboard.pdf)

## 9. Project Structure

- `data&analysis/` - Raw data and complete Excel analysis workbook
- `outputs/` - Final dashboard export
- `README.md` - Project documentation

## 10. Disclaimer

All datasets used in this project are simulated for educational and portfolio purposes.

This project does not contain confidential company information or actual insurance customer data.
