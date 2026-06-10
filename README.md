# -Banking-Analytics-Dashboard-
Interactive Banking Analytics Dashboard built using Power BI and DAX to analyze transaction volume, transaction value, branch performance, account types, and transaction trends through KPI cards and dynamic visualizations.
# Banking Analytics Dashboard

## Project Overview

This project presents an interactive Banking Analytics Dashboard built in Power BI to analyze banking transactions across multiple branches and transaction types.

The dashboard provides insights into transaction volume, transaction value, branch performance, account distribution, and transaction trends, helping stakeholders monitor banking operations and make data-driven decisions.

---

## Tools Used

- Power BI
- DAX
- Excel

---

## Dataset

The dataset contains banking transaction records with the following fields:

- Transaction_ID
- Date
- Account_ID
- Branch
- Account_Type
- Transaction_Type
- Amount

---

## Key Performance Indicators (KPIs)

- Total Transactions
- Total Amount
- Average Transaction
- Total Accounts

---

## Dashboard Features

### Transaction Analysis
- Transaction Value by Transaction Type
- Transaction Distribution Across Branches
- Transaction Type Performance Across Branches

### Branch Analysis
- Branch Contribution to Transaction Value
- Transaction Value Breakdown by Branch and Type

### Trend Analysis
- Annual Transaction Value

### Interactive Filters
- Branch
- Account Type
- Transaction Type
- Date

---

## DAX Measures

```DAX
Total Transactions =
COUNT(Transactions[Transaction_ID])

Total Amount =
SUM(Transactions[Amount])

Average Transaction =
AVERAGE(Transactions[Amount])

Total Accounts =
DISTINCTCOUNT(Transactions[Account_ID])
