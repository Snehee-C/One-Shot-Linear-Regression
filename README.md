# One-Shot Linear Regression

A function that builds a linear regression model from any dataset in one go. It handles scaling, checks multicollinearity with VIF and fits the model.

Tested on several datasets from the ISLR website and a red wine quality dataset from Kaggle.

## Known limits

- The file path is set inside the code, so you edit it before running
- It does not check linearity first, so it can fit a poor model when the relationship is not linear
