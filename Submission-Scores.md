This page serves for sharing and documenting different training approaches.

***

* Score: 0.99 - LEAKS
* Model: LightGBM 2-Fold
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 40,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse"
    }
    ```
* Training: 500 rds, no early stopping
* Features: NO OHE/Circular; Dropped Wind cols, seapressure, month;

***

* Score: 1.08
* Model: LightGBM 3-Fold
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 1250,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse"
    }
    ```
* Training: 1000 rds, 100rds early stopping
* Features: NO OHE/Circular; Dropped Wind cols, seapressure, month;

***

* Score: 1.08
* Average Eval Loss: 0.847
* Average Train Loss: 0.693
* Commit: 45a3e80
* Model: LightGBM
* Mode: cv (3 folds)
* Training: 1000 rds
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 40,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse",
        "verbosity": -1
    }
    ```
Output: https://github.com/energeeks/ashrae-energy-prediction/issues/57#issuecomment-560019127

***

* Score: 1.09
* Average Eval Loss: 0.755
* Average Train Loss: 0.742
* Commit: 797c0f9
* Model: LightGBM
* Mode: daywise_cv (2 folds)
* Training: 500 rds
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 40,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse",
        "verbosity": -1
    }
    ```
Output: https://github.com/energeeks/ashrae-energy-prediction/issues/44#issuecomment-560031171

***

* Score: 1.10
* Model: LightGBM 2-Fold
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 40,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse"
    }
    ```
* Training: 500 rds, no early stopping
* Features: NO OHE/Circular; Dropped Wind cols, seapressure, month; 

***

* Score: 1.11
* Model: LightGBM 2-Fold
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 40,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse"
    }
    ```
* Training: 2000/500 rds, no early stopping (2k rds better position in lb)
* Features: NO OHE/Circular; Dropped Wind cols, seapressure; 

***

* Score: 1.12
* Model: LightGBM 3-Fold
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 40,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse"
    }
    ```
* Training: 1000 rds / 100 early stopping
* Features: NO OHE/Circular; Dropped Wind cols, seapressure; 

***

* Score: 1.30
* Average Eval Loss: 0.890
* Average Train Loss: 0.831
* Commit: e2d9134 (split using weekofyear instead of dayofyear)
* Model: LightGBM
* Mode: daywise_cv
* Training: 500 rds, no early stopping
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 40,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse",
        "verbosity": -1
    }
    ```
Output: https://github.com/energeeks/ashrae-energy-prediction/issues/44#issuecomment-557613284

***

* Score: 1.31
* Average Eval Loss: 0.878
* Average Train Loss: 0.845
* Commit: 3bb1a7a
* Model: LightGBM
* Mode: daywise_cv
* Training: 500 rds, no early stopping
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 40,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse",
        "verbosity": -1
    }
    ```
Output: https://github.com/energeeks/ashrae-energy-prediction/issues/44#issuecomment-557535405

***

* Score: 1.36
* Model: LightGBM BY METER
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 40,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse"
    }
    ```
* Training: 500 rds, no early stopping
* Features: NO OHE/Circular; Dropped: Wind cols, seapressure; 

***

* Score: 2.61
* Model: LightGBM 2-Fold - Training per Building
* Parameters:
    ```python
    params = {
        "objective": "regression",
        "boosting": "gbdt",
        "num_leaves": 40,
        "learning_rate": 0.05,
        "feature_fraction": 0.85,
        "reg_lambda": 2,
        "metric": "rmse"
    }
    ```
* Training: 500 rds, no early stopping
* Features: NO OHE/Circular; Dropped Wind cols, seapressure, month, site_id, building_id; 