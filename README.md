# Data-201-Final-Project

# Predicting Changes to Grant Budgets (DATA 201 Final Project)

**Data source:** [Montgomery County, Maryland: Grants](https://data.montgomerycountymd.gov/Finance-Tax-Property/Grants/47ut-fa4t/about_data)

## Description
Each row in this dataset is a grant-funded budget line from Montgomery County, Maryland, with the amount the County Executive recommended and the amount the County Council approved. I predict whether the approved amount differed from the recommended amount (1 = changed, 0 = same). The predictors are fiscal year, service, department, program, expense category, expense type, fund type, and the recommended amount (log-transformed). After removing the 4,006 rows with no recommended amount, 2,976 rows remain: 1,981 unchanged and 995 changed.

## Main finding
The simple model matched the neural network. On the test set, the two models differ by about one row out of 744, so I would use the simpler logistic regression.

## Final results (test set, 744 rows)
| Model | Train accuracy | Test accuracy | Test recall (changed) |
|---|---|---|---|
| Logistic regression (baseline) | 0.968 | 0.961 | 0.976 |
| Neural network (5 hidden units, lr 0.001) | 0.970 | 0.960 | 0.972 |
