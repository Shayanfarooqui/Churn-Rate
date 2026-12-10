# Churn-Rate (Lloyds Dataset Practice Exercise)

A Python exploratory data analysis (EDA) and feature-aggregation exercise built around a multi-sheet customer churn dataset (`Customer_Churn_Data_Large - Lloyds.xlsx`). The workflow inspects data quality, standardizes dates and types, summarizes churn across customer segments, and aggregates transaction, customer service, and online activity records at the customer level.

## Dataset Overview

The workbook contains five sheets covering **1,000 unique customers** with an overall churn rate of **20.4%** (`204` churned vs. `796` retained):

| Sheet | Rows | Columns | Key Fields |
| :--- | :--- | :--- | :--- |
| `Customer_Demographics` | 1,000 | 5 | `CustomerID`, `Age`, `Gender`, `MaritalStatus`, `IncomeLevel` |
| `Transaction_History` | 5,054 | 5 | `CustomerID`, `TransactionID`, `TransactionDate`, `AmountSpent`, `ProductCategory` |
| `Customer_Service` | 1,002 | 5 | `CustomerID`, `InteractionID`, `InteractionDate`, `InteractionType`, `ResolutionStatus` |
| `Online_Activity` | 1,000 | 4 | `CustomerID`, `LastLoginDate`, `LoginFrequency`, `ServiceUsage` |
| `Churn_Status` | 1,000 | 2 | `CustomerID`, `ChurnStatus` (`0` = No, `1` = Yes) |

## What the Workflow Covers

1. **Data Sanity & Normalization:**
   - Checks shapes, column lists, duplicate `CustomerID` counts, and missing values across all sheets (zero missing values found across the loaded tables).
   - Converts date columns (`TransactionDate`, `InteractionDate`, `LastLoginDate`, and `ChurnDate` if present) using `pd.to_datetime` and casts `ChurnStatus` to nullable integer (`Int64`).
2. **Initial Churn EDA:**
   - Tracks overall class balance (`79.6%` non-churned, `20.4%` churned).
   - Breaks down churn rates by `Gender`, `MaritalStatus`, and `IncomeLevel`, and generates count plots, histograms, boxplots, and a numeric correlation heatmap via `Seaborn` and `Matplotlib`.
3. **Customer-Level Aggregations:**
   - **Customer Service (`agg_srv`):** Total interactions, complaint counts, and unresolved issue counts per customer.
   - **Online Activity (`agg_online`):** Average login frequency and most recent login date per customer.
   - **Transaction History (`agg_txn`):** Transaction count, total spend, average spend, and most recent transaction date per customer.

## Setup & Usage

### Prerequisites
- Python 3.10+
- `pandas`, `numpy`, `seaborn`, `matplotlib`, and `openpyxl` (for reading `.xlsx` files)

```bash
pip install pandas numpy seaborn matplotlib openpyxl
```

### Running the Script
1. Place `Customer_Churn_Data_Large - Lloyds.xlsx` inside your project directory.
2. Update `project_dir` in your script to point to your local folder.
3. Run the script or execute cells interactively in VS Code:

```bash
python churn_analysis.py
```

## Notes & Next Steps

- **Data Privacy:** Keep raw or sensitive datasets out of public version control (add data files to `.gitignore` if needed).
- **Planned Improvements:** Consolidate the customer master merge so `ChurnStatus` is joined once without duplicate suffix columns, fill missing values with `0` for customers with no service interactions, engineer recency features (days since last login/transaction), and test baseline churn models.
