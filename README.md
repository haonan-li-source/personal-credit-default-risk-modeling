[English](README.md) | [简体中文](README.zh-CN.md)

# Personal Credit Default Risk Prediction

This independent study compares five classification models for personal credit default prediction under substantial class imbalance. It focuses on the trade-off between ranking performance, minority-class detection, and the practical interpretation of borrower risk factors.

**Publication:** Haonan Li, "Comparative Study of Personal Credit Default Risk Prediction Based on Different Machine Learning Models," *ITM Web of Conferences* 80, 01016 (2025). [DOI: 10.1051/itmconf/20258001016](https://doi.org/10.1051/itmconf/20258001016)

![Recall F1 and ROC-AUC for the five credit-default models](docs/model-comparison.png)

*Visualization of the common-test-set results reported in Table 1 of the published paper. Accuracy is omitted from the figure because defaults represent only 6.68% of records; the README table below retains the headline model results.*

## Study design

- Approximately 150,000 borrower records and 10 credit or demographic features.
- Default prevalence of 6.68%.
- Missing-value treatment, outlier handling, feature scaling, and separate training, validation, and test sets.
- SMOTE applied only to the training data.
- Common holdout comparison of logistic regression, decision tree, random forest, XGBoost, and LightGBM.
- Evaluation with accuracy, precision, recall, F1, and ROC-AUC rather than a single headline metric.

## Main results

All five models were evaluated on the same held-out test set:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic regression | 0.7257 | 0.1422 | 0.6165 | 0.2310 | 0.7372 |
| Decision tree | 0.8581 | 0.2382 | 0.5107 | 0.3249 | 0.7953 |
| Random forest | 0.8149 | 0.2184 | **0.6858** | 0.3312 | **0.8391** |
| XGBoost | **0.8755** | 0.2650 | 0.4863 | 0.3431 | 0.8182 |
| LightGBM | 0.8725 | **0.2685** | 0.5267 | **0.3557** | 0.8312 |

Random forest produced the strongest ranking performance and default recall, while LightGBM produced the best precision and F1. LightGBM's F1 was approximately 54% higher than the logistic-regression result, but that improvement did not make it the best choice for every operating objective.

## Model interpretation

<p align="center">
  <img src="docs/random-forest-feature-importance.png" alt="Random forest feature importance" width="47%">
  <img src="docs/lightgbm-feature-importance.png" alt="LightGBM feature importance" width="47%">
</p>
<p align="center"><sub><strong>Left:</strong> Random forest &nbsp; · &nbsp; <strong>Right:</strong> LightGBM</sub></p>

Revolving credit utilization ranked first in the random-forest analysis, while number of dependents ranked first in the LightGBM analysis. Prior 30–59-day and 90-day delinquency behavior was also important in both models. Because these are model-based importance measures rather than causal effects, they indicate which variables informed predictions, not how changing a variable would change default risk.

## Conclusion

No single model dominated every business criterion. Random forest provided the strongest ranking performance and high default recall, while LightGBM produced the best reported F1 among the compared boosted and baseline models. The practical conclusion is therefore threshold- and cost-dependent: a lender should select a model and operating point according to the relative cost of missed defaults, unnecessary manual review, and inappropriate rejection of lower-risk applicants rather than maximizing accuracy alone.

## Repository contents

```text
data/        source-data access and field notes
docs/        model-comparison and feature-importance figures
```

[`data/README.md`](data/README.md) links the public data source and documents the target and ten borrower-level features. The DOI article records the full study design, model comparison, and reported results.

## My role

Independent researcher, sole author, and corresponding author. I designed the comparison, conducted the analysis, interpreted the results, and wrote the paper.

