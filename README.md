# SWYNEX Task 4 – Present quantified recommendations

## Files
- `retail-sales-raw (1).csv` – supplied original input (keep unchanged; include separately in your submission).
- `retail-sales-cleaned-working.csv` – working copy with exact duplicates removed, text categories normalized, parsed date helper and calculated sales/cost/profit/margin columns.
- `SWYNEX-Task4-analysis.xlsx` – original, cleaned, category KPIs, scenarios and data-quality summary.
- `decision-memo.docx` and `decision-memo.pdf` – decision memo.
- `presentation.pptx` – presentation.
- `quantified-scenarios.csv` – ranked actions and assumptions.
- `validation-evidence.csv` – three validation cases.

## Tools and steps
Python with pandas was used to inspect and transform the supplied CSV. The original data was preserved. Exact duplicate rows were removed; region/category text was trimmed and standardized. No missing price was imputed. Financial KPIs use priced, non-returned records. Date parsing is included only for quality checking; invalid dates remain missing.

## KPI definitions
Sales = quantity × unit_price. Cost = quantity × unit_cost. Gross profit = sales − cost. Gross margin = gross profit ÷ sales.

## Baseline
525 raw rows; 25 exact duplicates; 500 unique rows; 8 unique rows with missing unit_price; 10 unique rows with invalid dates; 492 priced rows; 452 priced non-returned records used for realized KPIs.
Realized sales $716,540.00; cost $465,111.83; gross profit $251,428.17; gross margin 35.09%.

## Assumptions and limitations
Scenario estimates are illustrative over the observed dataset period, not annualized forecasts. Office pricing assumes a 2% price increase with unchanged volume and cost. Electronics return prevention assumes 25% of flagged returned records are prevented and retained at their recorded contribution (refund/handling costs are not supplied). Accessories procurement assumes a 2% unit-cost reduction with no quality or service impact. The data is fictional practice data, not a real client engagement.

## Reproduction
Open the workbook in Excel or LibreOffice. Recalculate from the included original and working sheets. Validation cases and expected/observed results are in `validation-evidence.csv`. Keep the original input alongside all outputs when submitting.
