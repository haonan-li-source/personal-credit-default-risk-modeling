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

| Model/result | Value |
|---|---:|
| Random forest ROC-AUC | 0.8391 |
| Random forest recall | 0.6858 |
| LightGBM precision | 0.2685 |
| LightGBM F1 | 0.3557 |
| LightGBM F1 improvement over logistic regression | approximately 54% relative |

Revolving credit utilization, number of dependents, and prior delinquency behavior were among the most informative features. The model comparison also shows the operational tension in default screening: identifying more future defaults can increase the number of low-risk borrowers flagged for review.

## Conclusion

No single model dominated every business criterion. Random forest provided the strongest ranking performance and high default recall, while LightGBM produced the best reported F1 among the compared boosted and baseline models. The practical conclusion is therefore threshold- and cost-dependent: a lender should select a model and operating point according to the relative cost of missed defaults, unnecessary manual review, and inappropriate rejection of lower-risk applicants rather than maximizing accuracy alone.

## Repository contents

```text
data/        source-data access and field notes
docs/        code-availability and metric notes
```

The raw borrower data are not redistributed. The original publication code is not included in this repository, so the DOI article is the authoritative record of the reported experiment. Any future public reproduction will be identified as a separate implementation and checked against the published tables.

## My role

Independent researcher, sole author, and corresponding author. I designed the comparison, conducted the analysis, interpreted the results, and wrote the paper.

