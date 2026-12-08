# restaurant-tips-analysis# Restaurant Tips & Revenue Analysis

## Dataset
seaborn `tips` dataset via `sns.load_dataset('tips')`.
Fallback: https://raw.githubusercontent.com/mwaskom/seaborn-data/master/tips.csv

## Dependencies
Python 3.9+, pandas, matplotlib, seaborn
`pip install pandas matplotlib seaborn`

## How to run
1. Open the `.ipynb` notebook in Jupyter or Google Colab.
2. Run all cells (Runtime → Run all).

## Cleaning
- Raw rows: 244 | Missing values: 0 | Exact duplicates: 1
- Dropped rows missing total_bill/tip/day/time: 0
- Dropped non-positive bills: 0
- Duplicate kept: no transaction ID, so identical rows may be genuine separate bills.

## KPIs
- Total revenue (bill sum): 4827.77
- Mean tip %: 16.08%

## Revenue tables
| Day | Revenue |
|---|---|
| Thur | 1096.33 |
| Fri | 325.88 |
| Sat | 1778.40 |
| Sun | 1627.16 |

| Time | Revenue |
|---|---|
| Lunch | 1167.47 |
| Dinner | 3660.30 |

Both sum to 4827.77 (reconciled).

## Charts
![Revenue charts](revenue_charts.png)

## Findings
1. Dinner = 75.82% of revenue (3660.30 of 4827.77).
2. Sat + Sun = 70.54% of revenue; Friday is lowest (325.88, 19 bills).
3. Mean tip is 16.08%; Lunch 16.41% vs Dinner 15.95%, so the difference is small.

## Acceptance checks
- [x] Cleaning counts, KPIs, and grouped tables shown in notebook output
- [x] Day and time totals reconcile with overall revenue
- [x] Charts match tables (bar labels show the same values)
- [x] Three findings cite actual output

## Incomplete checks
None.

## Out of scope
No dashboard, prediction, or statistical significance tests.
