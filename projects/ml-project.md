---
layout: project
---

# Can we predict which Titanic passengers survived?

## The business question
Can passenger characteristics help predict survival?

## The data
The Kaggle dataset contains 891 labeled training passengers and 418 test passengers.

## What I did
I cleaned missing values, created family-size and title features, compared four model types and tuned gradient boosting using five-fold cross-validation.

## What I found
The tuned gradient boosting model reached 84.3% cross-validation accuracy versus a 61.6% baseline. Survival rates were higher for women and first-class passengers in the training data.

## Why it matters
The analysis demonstrates how historical data and model comparisons can support predictions and identify patterns in outcomes.

## Tools
Python, pandas, scikit-learn, XGBoost.

👉 [See my full notebook](https://github.com/cdeegs/portfolio/blob/main/projects/notebook6dff19864b.ipynb)
