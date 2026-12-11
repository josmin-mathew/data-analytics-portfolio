# Mortgage Loan Pipeline & Operational Performance Analysis – Power BI

## 1. Project Overview

This project presents an interactive Power BI dashboard designed to analyze mortgage loan pipeline performance, funding operations, lender activity, and loan processing efficiency.

The report transforms a synthetic dataset of 5,000 mortgage applications into meaningful business insights through data preparation, DAX calculations, interactive visualizations, and detailed performance analysis.

## 2. Business Objectives

- Monitor mortgage application volume and funding performance.
- Analyze application statuses and funding outcomes.
- Compare application and funding activity across lenders.
- Evaluate loan officer and loan processor performance.
- Measure average mortgage funding turnaround time.
- Enable interactive exploration of operational performance.

## 3. Dataset Description

- **Records:** 5,000 fictional mortgage applications
- **Geographic scope:** United States
- **Data period:** 2025–2026
- **Columns:** 19
- **Data source:** Synthetic dataset created for portfolio demonstration.

The dataset includes application details, lender information, loan officer and processor assignments, loan amounts, application statuses, submission dates, and funding dates.

## 4. Data Preparation & Transformation

Data preparation was performed using Power Query.

Key activities included:
- Reviewing column data types and applying appropriate formats.
- Checking application ID uniqueness.
- Reviewing missing and blank values.
- Preserving blank funding dates for applications that had not been funded.
- Preparing the dataset for accurate reporting and analysis.

## 5. Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Applications | 5,000 |
| Funded Applications | 2,398 |
| Funding Rate | 47.96% |
| Total Funded Loan Amount | $1,148,380,000 |
| Average Days to Fund | 32 days |

## 6. DAX Measures & Analytical Calculations

The report uses 27 DAX measures to support KPI reporting and business analysis.

Measures cover:
- Application and funding volume
- Approval, decline, withdrawal, and funding rates
- Funded, approved, declined, pending, and unfunded loan amounts
- Average loan amount and average funding turnaround
- Lender, loan officer, loan processor, and state counts

## 7. Dashboard Pages & Features

### Executive Dashboard
Provides an overview of mortgage application and funding performance through KPI cards, monthly trends, and lender-level comparisons.

### Filters & Detailed Analysis
Provides application status distribution, loan processor activity, average days to fund, and lender funding turnaround analysis.

### Lender Performance Details
Uses drill-through functionality to explore application volume by loan officer for an individual lender.

### Interactive Features
- Dropdown slicers for lender, state, loan type, and application status.
- Custom report-page tooltips for lender and loan processor analysis.
- Drill-through navigation for lender-specific analysis.
- Back navigation to return to the previous report page.

## 8. Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel

## 9. Project Scope & Data Disclaimer

This project is an independent portfolio demonstration using fictional, synthetic mortgage data. It does not contain actual borrower information, confidential business records, or proprietary company data.

The dashboard demonstrates practical data analytics capabilities in data transformation, KPI development, DAX calculations, interactive reporting, and operational performance analysis.
