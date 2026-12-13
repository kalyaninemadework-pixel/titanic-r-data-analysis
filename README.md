# Titanic Dataset — R Data Analysis & Predictive Modeling

An end-to-end R data analysis and classification project covering exploratory visualization, statistical hypothesis testing, and survival modeling on the Titanic dataset (completed as part of a Data Analyst internship with Unified Mentor Pvt. Ltd.).

## Project Breakdown

### 1. Preprocessing & Feature Engineering
- Median `Age` imputation grouped by `Pclass` and `Sex`.
- Converted `Cabin` into a binary `Cabin_Known` indicator.
- Capped `Fare` outliers at the 99th percentile and normalized numerical features.
- Encoded categorical predictors (`Sex`, `Pclass`, `Embarked`) and engineered `FamilySize`.

### 2. Exploratory Visualization (`week2_visualization.R`)
- Built 8 `ggplot2` diagnostics comparing survival across `Sex`, `Pclass`, `Age`, and `Fare`, including density plots, boxplots, heatmaps, and correlation checks.
- Observed survival split: `74%` for female passengers vs. `19%` for male passengers (`97%` in 1st-class females vs. `14%` in 3rd-class males).

### 3. Statistical Testing & Modeling (`week3_statistical_modeling.R`)
- Ran Chi-Square and t-tests to validate feature relationships with survival.
- Trained and compared Logistic Regression (`81.46%` accuracy, `AUC = 0.8721`) against a Decision Tree baseline (`79.21%` accuracy).
- Ranked top predictors: `Sex > Pclass > Cabin_Known > FamilySize`.

## Key Summary

| Factor | Correlation | Observed Pattern |
| :--- | :--- | :--- |
| Sex (Female) | r = -0.54 | 74.2% survival |
| Passenger Class | r = -0.34 | 1st class: 63%, 3rd class: 24% |
| Fare | r = +0.26 | Survivors paid 2.2x higher median fare |
| Age | r = -0.08 | Children (0–12): 59% survival |

## Author

Kalyani Gajanan Nemade | Unified Mentor Pvt. Ltd.
