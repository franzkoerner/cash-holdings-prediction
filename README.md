# Coursework: Cash Holdings of US Firms

Coursework at Martin Luther University Halle-Wittenberg (2026).

The project tests whether a firm's cash-to-assets ratio can be predicted from the fundamentals it reports to the SEC. It uses the 2023 annual reports of about 2,900 US firms and compares OLS, Elastic Net, a regression tree, random forest, gradient boosting and a neural network, each with and without PCA, using repeated cross-validation.

The report as PDF: [Coursework_Cash_Franz_Koerner.pdf](Coursework_Cash_Franz_Koerner.pdf)

## Results

The non-linear models clearly outperform the linear ones, with gradient boosting performing best. The single regression tree overfits, and PCA does not improve any of the models.

![Cross-validated RMSE by model](https://franzkoerner.com/projekte/cash-holdings/modellvergleich.png)

*Cross-validated RMSE by model, with and without PCA.*

## Data

The data are not included in this repository.

- SEC financial statements: [Enhanced US-GAAP Financial Statement Data Set](https://www.kaggle.com/datasets/vadimvanak/enhanced-us-gaap-financial-statement-data-set) (Kaggle). The files `submissions.csv` and `figures.parquet` are expected in `datasets/US-GAAP_financial_statement_data/`.
- Industry data by Aswath Damodaran: `betas23.xls`, `pbvdata23.xls`, `inshold24.xls` and `indname.xlsx` from [Damodaran Online](https://pages.stern.nyu.edu/~adamodar/), expected in `datasets/`.

## Running

Requires R, Quarto and the packages tidyverse, here, arrow, readxl, janitor, skimr, caret, glmnet, rpart, randomForest, gbm, nnet, factoextra, ggcorrplot and patchwork.

```         
quarto render Coursework_Cash_Franz_Koerner.qmd
```