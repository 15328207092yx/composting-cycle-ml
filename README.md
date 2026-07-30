# Interpretable Machine Learning Analysis of Composting Duration

## Overview

This repository contains the dataset and analysis code supporting our study on the process factors associated with composting-duration variation.

The dataset comprises 257 real composting cases compiled from 75 peer-reviewed publications. It includes feedstock properties, operating conditions, stage-specific thermal indicators, total composting duration, and publication-source identifiers.

Machine-learning models were used to compare predictive performance and identify influential process features. SHAP, permutation feature importance, PDP–ICE, sensitivity analysis, and structural equation modeling (SEM) were subsequently applied to interpret the model results and examine structural associations among key variables.

The models are intended for process interpretation rather than direct industrial optimization, real-time control, or causal-effect identification.

## Repository Contents

| File | Description |
|---|---|
| `github.csv` | Compiled analytical dataset containing model variables, composting duration, and publication-source identifiers |
| `Initial_training.ipynb` | Data loading, preprocessing, exploratory analysis, and initial comparison of machine-learning models |
| `Hyperparameter_optimization.ipynb` | Hyperparameter optimization and grouped nested model validation |
| `shap_efi_pfi.ipynb` | SHAP and feature-importance analyses |
| `pdp_ice.ipynb` | Partial dependence plots and individual conditional expectation analyses |
| `Sensitivity.ipynb` | Sensitivity analyses under different data and operating conditions |
| `SEM.ipynb` | Structural equation modeling and pathway-association analysis |

## Validation Framework

A nested group-wise validation framework was used to account for dependencies among records originating from the same publication.

In the outer loop, repeated `GroupShuffleSplit` was applied using publication identifiers as the grouping variable. Approximately 80% of the publications were assigned to the training set and 20% to the held-out test set in each split.

Within each outer training set, five-fold `GroupKFold` cross-validation was used for hyperparameter optimization. All preprocessing procedures were fitted exclusively on the corresponding training subsets and subsequently applied to the validation or test data.

This design ensured that records from the same publication did not appear simultaneously in the training and test sets.

## Recommended Running Order

Run the notebooks in the following order:

1. `Initial_training.ipynb`
2. `Hyperparameter_optimization.ipynb`
3. `shap_efi_pfi.ipynb`
4. `pdp_ice.ipynb`
5. `Sensitivity.ipynb`
6. `SEM.ipynb`

The dataset file should be placed in the same directory as the notebooks unless the file paths in the code are modified accordingly.

## Software Requirements

The analyses were conducted in Python using Jupyter Notebook. The principal packages include:

- pandas
- NumPy
- scikit-learn
- XGBoost
- SHAP
- SciPy
- Matplotlib
- Seaborn
- semopy

The required packages can be installed using:

```bash
pip install pandas numpy scikit-learn xgboost shap scipy matplotlib seaborn semopy jupyter
