# Heat-Exchanger Fouling Prediction and Model Comparison

This project compares machine-learning regressors for predicting fouling resistance, `Rf_m2K_W`, from a digitized heat-exchanger experiment. The main analysis is implemented in `Fouling_ML_Model_Comparison.ipynb`.

The dataset contains 1,000 rows from one continuous run. The default analysis uses 10 leakage-free physics features and holds out the final 30% of the run for testing.

> **Interpretation warning:** `Rf` is calculated from heat duty and LMTD, which are derived from the same temperatures and flow measurements used as inputs. A high R2 can therefore indicate reconstruction of the workbook calculation rather than genuine learning or forecasting of fouling behavior.

## Analysis Summary

The notebook covers:

- Loading and validating `DIG_Fouling_data_feature_engineered.xlsx`
- Checking missing values, duplicate rows, constants, ranges, heat balance, and time ordering
- Recomputing fouling resistance independently
- Pearson and Spearman correlation analysis
- VIF, autocorrelation, and leakage diagnostics
- Leakage-free feature-set creation
- A 70/30 chronological train/test split
- Training-only time-series cross-validation
- Hyperparameter tuning for AAKR
- Comparison with naive mean and time-linear baselines
- Residual, permutation-importance, prediction, and validation-scheme analysis
- Random-split versus chronological-split demonstrations

## Dataset

Main file: `DIG_Fouling_data_feature_engineered.xlsx`

Workbook details:

- Sheet: `Feature_Engineered`
- Rows: 1,000
- Target: `Rf_m2K_W`
- Time range: approximately 0 to 632 hours
- Time step: approximately 0.633 hours

The default `physics` feature set is:

- `TempHotIn`
- `TempHotOut`
- `TempColdIn`
- `TempColdOut`
- `Fhot`
- `Fcold`
- `Time_hr`
- `Delta_Thot`
- `Delta_Tcold`
- `Flow_Ratio`

Target-derived and leakage-prone columns are excluded. These include overall heat-transfer coefficient `U` columns, heat-duty-derived values, fouling indices, rolling `Rf` values, growth rates, and other columns that directly encode the answer.

## Models

The notebook defines seven requested models:

| Model | Family |
|---|---|
| Linear Regression | Linear |
| Ridge Regression | Linear |
| SVR with linear kernel | Kernel |
| Random Forest | Tree ensemble |
| Gradient Boosting | Boosting |
| XGBoost | Boosting |
| AAKR | Kernel regression |

AAKR (Auto-Associative Kernel Regression) variants tested in the notebook:

- Plain Gaussian-kernel AAKR
- Hybrid AAKR: Ridge trend plus kernel regression on residuals
- Local-linear AAKR: locally weighted Ridge regression

The selected AAKR configuration recorded in `AAKR_Hyperparameter_Tuning_Summary.txt` is:

- Variant: HybridAAKR
- Kernel bandwidth: `0.35`
- Ridge alpha: `1.0`
- Training-only time-series CV RMSE: `7.126e-05`

## Evaluation Strategy

The final test set is the last 30% of the experiment. It is not randomly sampled and is not used for model or hyperparameter selection.

For AAKR tuning, the notebook uses forward-chaining cross-validation on the 70% training block:

- 5 folds for the general time-series comparison
- 3 folds in the AAKR grid-search configuration
- 10-row gap between training and validation sections
- Preprocessing fitted only on each training fold

Metrics include:

- R2
- Mean absolute error (MAE)
- Root mean squared error (RMSE)
- Training/test overfit gap
- Comparison against mean and linear-in-time baselines

## Recorded Results

The primary seven-model comparison reports AAKR as the best requested model on the held-out block:

| Model | Test R2 | Test MAE | Test RMSE |
|---|---:|---:|---:|
| AAKR | 0.964922 | 5.1e-05 | 6.7e-05 |
| Ridge | 0.958253 | 5.2e-05 | 7.3e-05 |
| Linear | 0.958250 | 5.2e-05 | 7.3e-05 |
| SVR-linear | 0.953978 | 5.4e-05 | 7.7e-05 |
| Gradient Boosting | 0.803301 | 1.28e-04 | 1.59e-04 |
| XGBoost | 0.785396 | 1.30e-04 | 1.66e-04 |
| Random Forest | 0.421384 | 2.17e-04 | 2.72e-04 |

The separate training-only AAKR tuning summary reports a held-out R2 of `0.971167` for the selected HybridAAKR configuration, with MAE `4.4e-05` and RMSE `6.1e-05`. This differs from the general comparison table, which records the post-tuning AAKR setup as `0.964922`.

An extended `model_results.csv` comparison includes additional algorithms and reports the following top chronological test scores:

| Model | Test R2 | Test MAE | Test RMSE |
|---|---:|---:|---:|
| Polynomial Ridge | 0.995389 | 1.7e-05 | 2.4e-05 |
| Gaussian Process | 0.988831 | 2.8e-05 | 3.8e-05 |
| SVR-RBF | 0.980643 | 3.0e-05 | 5.0e-05 |

Full values are available in `model_results.csv`.

## Key Data Caveats

The included validation report flags several important limitations:

- The rows represent a digitization grid rather than independently logged sensor samples.
- Lag-1 target autocorrelation is 0.92, so neighboring rows are highly similar.
- The median heat-balance error is 64.2%.
- 97% of rows have heat-balance error above 20%.
- A temperature level shift and operating-condition change may occur around 258-271 hours.
- `U_clean` is provisional and uses the median of the first 20 rows.
- The held-out result is one chronological block from one continuous experiment, not performance across independent experiments.

These limitations reduce confidence in claiming that the models learned the true fouling mechanism or can forecast a future independent run.

## Project Outputs

| File | Description |
|---|---|
| `Fouling_ML_Model_Comparison.ipynb` | Complete analysis notebook |
| `DIG_Fouling_data_feature_engineered.xlsx` | Feature-engineered dataset |
| `model_results.csv` | Final model metric comparison |
| `test_predictions.csv` | Actual and predicted test-block values |
| `validation_scheme_comparison.csv` | Random, blocked, rolling-origin, and held-out R2 results |
| `data_validation_report.csv` | Data-quality and physics validation checks |
| `AAKR_Hyperparameter_Tuning_Summary.txt` | AAKR tuning and interpretation summary |

Plot directories:

- `Final_All_Plots/`
- `NEW_results plot/`
- `Results Plots/`

## Setup

Create and activate a Python environment, then install the core dependencies:

```bash
python -m pip install jupyter notebook pandas numpy scipy matplotlib seaborn openpyxl scikit-learn xgboost
```

XGBoost is used by the notebook. OpenPyXL is needed to read the `.xlsx` workbook.

## Run

From the project directory:

```bash
jupyter notebook Fouling_ML_Model_Comparison.ipynb
```

Run the cells in order. The default configuration loads:

```text
DIG_Fouling_data_feature_engineered.xlsx
Sheet: Feature_Engineered
Target: Rf_m2K_W
Feature set: physics
Training fraction: 70%
Random state: 42
```

At the end of the notebook, these result files are regenerated:

- `model_results.csv`
- `validation_scheme_comparison.csv`
- `test_predictions.csv`
