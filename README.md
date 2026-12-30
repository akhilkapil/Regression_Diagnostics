# Regression diagnostics for concrete compressive strength

For a fixed concrete mix, how well does a linear model predict the difference in strength between two ages?

The [analysis notebook](Regression_Diagnostics.ipynb) fits an ordinary least squares (OLS) model with `statsmodels` on 1,030 observations. The model explains **61.5% of the variation in strength** in this sample (R² = 0.615, adjusted R² = 0.612), yet it overestimates strength for the samples near 365 days.

## One mix, two ages

Compare indices 2 and 3 in the notebook’s `df.head()` output. All seven ingredient quantities match. With an age coefficient of 0.1142 MPa per day, the model predicts a **10.85 MPa** difference over 95 days. The measured difference is **0.78 MPa**.

| Row index | Age (days) | Measured strength (MPa) | Fitted strength (MPa) | Residual (MPa) |
| --- | ---: | ---: | ---: | ---: |
| 2 | 270 | 40.27 | 56.80 | −16.53 |
| 3 | 365 | 41.05 | 67.65 | −26.60 |

Fitted values are approximate, calculated from the rounded coefficients in the saved OLS summary. A residual is measured strength minus fitted strength. At 365 days, the model overestimates strength by about 26.6 MPa.

Look at the last chart under **Residuals vs predicting variables**. The other points near 365 days also fall below zero. Does the same daily increase in strength make sense at both early and late ages?

## How to read the other diagnostics

| Question | What the saved output shows |
| --- | --- |
| Is the error spread consistent? | In **Fitted vs residuals**, the vertical spread is wider around 50–60 MPa than around 10–20 MPa. This raises concerns about constant variance and the model’s reported nonrobust standard errors. |
| Do residuals look normal? | The histogram of normalized residuals is roughly bell-shaped. The Q–Q plot follows the line most closely in the middle and departs from it in the tails. |
| Which observations warrant review? | A few spikes stand out in **Cook’s distance**. Those rows may have more influence on the fit. The plot alone cannot establish that they are data errors. |

## Three notebook outputs to interpret with care

- **Coefficient significance.** The `yes_no` helper treats every nonzero p-value as significant. At the notebook’s 0.01 cutoff, six of eight predictors meet the threshold. Coarse aggregate (p ≈ 0.055) and fine aggregate (p ≈ 0.060) do not.
- **Shapiro–Wilk test.** The printed interpretation is reversed. The saved message corresponds to `p < 0.01`, which is evidence against normality. The exact p-value is unknown.
- **Variance inflation factors (VIF).** The calculation uses `df1[:-1]`, which drops the last row and keeps the target column. The loop counts the letters in `target`, so it reports only six predictors. The extent of multicollinearity across all eight predictors remains unresolved.

## Reviewing and rerunning the analysis

You can inspect the saved plots and tables directly on GitHub. To rerun the notebook, supply `Concrete_Data.xls` and update the local path in `pd.read_excel(...)`. Match the original headers shown in the saved `df.columns` output. The notebook uses this column order.

1. Cement, blast furnace slag, fly ash, water, superplasticizer, coarse aggregate and fine aggregate, each in kg/m³ (`Component1` through `Component7`).
2. Age in days (`Age`).
3. Concrete compressive strength in MPa (`target`).

The notebook records Python 3.8.3 and imports pandas, NumPy, Matplotlib, seaborn, statsmodels and SciPy. It uses IPython’s `%matplotlib inline` command.

**Reproducibility limits.** The repository omits the workbook and does not document its source or the exact package versions. The notebook reports no held-out evaluation, so prediction error on new mixes is unknown.
