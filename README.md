# week3client-project
# Logistify AI — Week 3 Batch Scorer

## Summary
Scikit-learn `Pipeline` + `ColumnTransformer` batch scorer for `aiml_shipments.csv`, including preprocessing, model evaluation, and a feature importance chart.

## Held-Out Metrics & Timing Validation (1,000 Rows)
| Model | Split | ROC-AUC / Accuracy | F1 | 1,000-Row Batch Time | Target (<30s) |
| --- | --- | --- | --- | --- | --- |
| Baseline | Held-out | _paste actual_ | _paste actual_ | _paste actual_ | Pass/Fail |
| Selected Model | Held-out | _paste actual_ | _paste actual_ | _paste actual_ | Pass/Fail |

## Limitations & Risks
- Exclude post-delivery/target-leaking columns from training features.
- Cold-start routes or carriers may drift until retrained.
- Timing depends on runtime hardware and dataset schema.
-
