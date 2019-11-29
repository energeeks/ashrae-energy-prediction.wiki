This page serves for sharing and documenting different training approaches.
It is split into a Submission section for training with 100% of training data and a CV-section.

# Submission Scores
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
***