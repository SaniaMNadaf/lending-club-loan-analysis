# Lending Club Loan Analysis

Reproducible pipeline (Google Colab + pandas) that profiles, cleans and reports on the Lending Club loan dataset.

**Dataset:** [Kaggle - Lending Club Loan Data](https://www.kaggle.com/datasets/adarshsng/lending-club-loan-data-csv)
(`loan.csv`, 1.2 GB, plus `LCDataDictionary.xlsx`)

## Deliverables

| Output | File |
| --- | --- |
| Source dataset | [Kaggle - Lending Club Loan Data](https://www.kaggle.com/datasets/adarshsng/lending-club-loan-data-csv) |
| Data exploration and processing notebook | `notebooks/lending_club_analysis.ipynb` |
| Data model (ER diagram) | `diagrams/lending_club_data_model.png` |
| Data dictionary | `DATA_DICTIONARY.md`, `full_data_dictionary_145_columns.xlsx` / `.csv` |
| Fill rate report | `reports/Fill_Rate_Report.docx`, `outputs/fill_rate_report.csv` |
| Cleaned dataset | `data/processed/clean_loans.parquet.zip` |
| Data cleaning summary and cleanliness report | `outputs/data_cleaning_summary.csv`, `reports/Data_Cleanliness_Report.docx` |
| Report A - Payable assessment | `outputs/payable_assessment.zip` (full), `outputs/payable_assessment_sample.csv` (first 1,000 rows) |
| Report B - Monthly avg disbursement | `outputs/monthly_avg_disbursement.csv` |
| Industry requirement - affordability band vs outcome | `outputs/affordability_outcome_validation.csv`, `outputs/payable_band_loan_status_counts.csv`, `outputs/charge_off_by_band.png` |
| Final report (methodology and results) | `reports/Final_Project_Report.docx` |
| One-page project summary | `reports/Project_Summary_1_Page.docx` |

## Dataset findings

- 2,260,668 rows x 145 columns, a single denormalised loan table (one row per loan). Issue dates span roughly 2007-2018 (139 distinct months).
- `id`, `member_id` and `url` are 100% empty. No loan id or borrower id exists in the source.
  - A surrogate key `loan_key` (row number in the raw file) is the loan primary key.
  - `borrower_id` in Report A is `loan_key`. It identifies a **loan, not a person**.
- 0 exact duplicate rows (checked across all 145 columns using row hashes).
- Many hardship/settlement columns are very sparse (under 1% filled), which is expected.

## Method

1. **Inventory and profiling** - file list, shape, nulls, categories.
2. **Fill rate** - valid values / total records per column (blanks and placeholders such as `N/A`, `null`, `?` treated as invalid).
3. **Cleaning** - trim whitespace, standardise placeholders, coerce numerics, parse `issue_d` with `%b-%Y`. A row is quarantined only if a mandatory loan field is unusable (`loan_amnt`, `funded_amnt`, `installment`, `issue_d`, `loan_status`). Missing or invalid income does not remove the row; it makes the loan "Not assessable" for Report A.
4. **Cleanliness %** = records after cleaning / source records x 100.
5. **Report A** - `monthly_income = annual_inc / 12`; `ratio = installment / monthly_income x 100`.

   | Ratio | Payable |
   | --- | --- |
   | 0-30% | Definitely yes |
   | >30-50% | Yes |
   | >50-80% | May be |
   | >80% | No |

6. **Report B** - average `funded_amnt` per issue month (`YYYY-MM`), sorted by average descending.
7. **Industry requirement** - charge-off rate per Payable band, joined on `loan_key`.

## Results

**Cleanliness**

| Metric | Value |
| --- | --- |
| Source records | 2,260,668 |
| Duplicate rows removed | 0 |
| Invalid mandatory records quarantined | 0 |
| Records retained | 2,260,668 |
| **Data cleanliness** | **100%** |
| Retained but income not assessable | 1,671 |

Fill rate and cleanliness are different measures; see `fill_rate_report.csv` for per-column detail.

**Report A (2,258,997 assessable loans)**

| Payable | Loans |
| --- | --- |
| Definitely yes | 2,247,271 |
| Yes | 8,109 |
| May be | 2,039 |
| No | 1,578 |

Boundary tests (installment 300 / 300.01 / 500 / 500.01 / 800 / 800.01 at annual income 12,000) classify correctly.

**Report B** - 139 months. The highest average is 2018-09 at 16,281.32.

**Industry requirement - charge-off rate by band** (final outcomes only)

| Payable | Eligible final loans | Fully paid | Charged off | Charge-off rate |
| --- | --- | --- | --- | --- |
| Definitely yes | 1,303,720 | 1,042,125 | 261,595 | 20.07% |
| Yes | 1,586 | 1,053 | 533 | 33.61% |
| May be | 409 | 273 | 136 | 33.25% |
| No | 335 | 243 | 92 | 27.46% |

Loans with no final outcome yet (952,947, mostly `Current`) are excluded.

**Interpretation:** loans at or below 30% payment-to-income have a clearly lower charge-off rate than the other bands. The other three bands are not ranked as the rule would suggest. "No" is lower than "Yes" and "May be", but these bands have only a few hundred loans each, so their rates are noisy and the differences between them are not reliable.

**Limitations:** this shows historical association only, not causation, and it is not a validated credit-decision model. Income is self-reported. Loans in the high-burden bands were already approved by the lender, so they are a selected group. Unresolved loans are excluded, so recent loans are under-represented. The "Does not meet the credit policy" statuses were counted as final outcomes. `Default` (31 loans) was excluded. Other factors (grade, DTI, purpose) are not controlled for.

## Performance

- Reading only needed columns: about 487 MB -> 12 MB per 200k rows (about 39x smaller). Full file: about 5.4 GB -> about 140 MB (estimate).
- Chunked monthly aggregation (200k rows per chunk, only `issue_d` and `funded_amnt` read) ran in about 34 s and used only about 44 MB of extra RAM. Its result matched Report B (max difference 0.005, rounding).
- The full dataset (2.26M rows) exceeds the 1M-row minimum, so no sampling was needed.
- Report A (`payable_assessment.csv`) is about 93 MB, so the zipped copy `outputs/payable_assessment.zip` is stored in the repository instead of the raw CSV (GitHub warns above 50 MB). `outputs/payable_assessment_sample.csv` holds the first 1,000 rows for quick viewing.

## Assumptions

- The 30/50/80% thresholds apply to monthly installment divided by monthly income (`annual_inc / 12`). Confirm with the evaluator.
- `total_loan_amt` = `loan_amnt` (requested). Report B uses `funded_amnt` (disbursed).
- `borrower_id` = surrogate `loan_key`, because `member_id` is empty.

## Folder structure

```
lending-club-project/
├── data/
│   └── processed/       # cleaned data (clean_loans.parquet) + quarantine file
├── notebooks/           # Colab notebook
├── outputs/             # reports, CSVs and chart
├── diagrams/            # data model
├── reports/             # Word reports and one-page summary
├── DATA_DICTIONARY.md
├── full_data_dictionary_145_columns.xlsx / .csv
└── README.md
```

## How to run (Google Colab)

1. Store the Kaggle token as a Colab secret (`KAGGLE_API_TOKEN`) or paste it at the prompt. Never commit tokens.
2. Run the notebooks in order. The raw data downloads into `data/raw/`.
3. Outputs are written to `outputs/`; copy them to Drive or commit them to git.
