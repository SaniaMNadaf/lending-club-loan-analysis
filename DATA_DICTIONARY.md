# Data Dictionary and Data Model

The source is a single denormalised loan table (`loan.csv`, one row per loan), so the model is one fact table plus a date dimension. No borrower table exists: `member_id` is 100% empty, so no borrower dimension is created.

## Relationship

```
Dim_Date (date_key PK) 1 ────── * Fact_Loan (loan_key PK, issue_date_key FK)
```

## Fact_Loan (one row per loan)

| Column | Source column | Type | Meaning | Example | Nullable | Key | Transformation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| loan_key | (generated) | int | Surrogate loan identifier (row number in raw file); source `id` is empty | 1 | No | PK | Generated before any cleaning |
| issue_date_key | issue_d | date | Month the loan was issued; links to Dim_Date | 2018-12-01 | No | FK | Parsed with `%b-%Y` to the first day of the month |
| loan_amnt | loan_amnt | float | Amount requested by the borrower | 2500 | No | | Coerced to numeric; must be > 0 |
| funded_amnt | funded_amnt | float | Amount actually funded/disbursed | 2500 | No | | Coerced to numeric; must be >= 0 |
| installment | installment | float | Scheduled monthly payment | 84.92 | No | | Coerced to numeric; must be >= 0 |
| annual_inc | annual_inc | float | Borrower self-reported annual income | 55000 | Yes (4 nulls plus zero/negative values) | | Coerced to numeric; invalid means "Not assessable" |
| loan_status | loan_status | string | Current loan status | Fully Paid | No | | Trimmed |
| term | term | string | Number of scheduled payments | 36 months | Yes | | Trimmed |
| grade | grade | string | Lending Club loan grade | B | Yes | | Trimmed |
| purpose | purpose | string | Borrower's stated purpose | debt_consolidation | Yes | | Trimmed |

## Dim_Date

| Column | Type | Meaning | Example | Key |
| --- | --- | --- | --- | --- |
| date_key | date | First day of the issue month | 2018-12-01 | PK |
| full_date | date | Same as date_key | 2018-12-01 | |
| year | int | Calendar year | 2018 | |
| month | int | Calendar month (1-12) | 12 | |
| year_month | string | `YYYY-MM` label used in Report B | 2018-12 | |

## Source-to-output mapping

| Output field | Source | Notes |
| --- | --- | --- |
| borrower_id | loan_key (surrogate) | Identifies a loan, not a person; `member_id` and `id` are empty |
| monthly_installment | installment | |
| total_loan_amt | loan_amnt | Requested amount (assumption) |
| annual_income | annual_inc | |
| Payable | derived | Installment / (annual_inc / 12) x 100 banded at 30 / 50 / 80 |
| issue_dt | issue_d | Month, formatted `YYYY-MM` |
| avg_loan_amt_disbursed | funded_amnt | Mean per month, rounded to 2 decimals |

## Loan status handling (industry requirement)

| Status | Treatment |
| --- | --- |
| Fully Paid; Does not meet the credit policy. Status:Fully Paid | Final: fully paid |
| Charged Off; Does not meet the credit policy. Status:Charged Off | Final: charged off |
| Current, In Grace Period, Late (16-30 days), Late (31-120 days), Default | Excluded (unresolved or not a clear final outcome) |
