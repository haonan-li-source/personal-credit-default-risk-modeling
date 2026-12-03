# Data access

Raw borrower records are not redistributed in this repository. The study used the public [Give Me Some Credit competition dataset](https://www.kaggle.com/c/GiveMeSomeCredit). Users should obtain the data from its original distribution channel and follow the current terms of use.

The model target is `SeriousDlqin2yrs`, indicating serious delinquency within two years. The analysis uses the following 10 borrower-level credit and demographic features after excluding the row identifier:

| Field | Study interpretation |
|---|---|
| `RevolvingUtilizationOfUnsecuredLines` | Revolving unsecured-credit utilization |
| `age` | Borrower age |
| `NumberOfTime30-59DaysPastDueNotWorse` | Count of 30–59-day past-due events |
| `DebtRatio` | Reported debt ratio |
| `MonthlyIncome` | Reported monthly income |
| `NumberOfOpenCreditLinesAndLoans` | Open credit lines and loans |
| `NumberOfTimes90DaysLate` | Count of 90-day delinquency events |
| `NumberRealEstateLoansOrLines` | Real-estate loans or credit lines |
| `NumberOfTime60-89DaysPastDueNotWorse` | Count of 60–89-day past-due events |
| `NumberOfDependents` | Reported number of dependents |

The published study used median imputation for missing income and dependent counts, capped extreme delinquency counts, corrected implausible ages, and applied SMOTE only after the training, validation, and test split. These notes describe the published workflow; they are not a replacement for the unavailable original analysis code.

