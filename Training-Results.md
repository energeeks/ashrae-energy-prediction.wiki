This page serves for sharing and documenting different training approaches.
It is split into a Submission section for training with 100% of training data and a CV-section.

# Submission Scores
| Score | Algorithm | Params | Features
| :---         |     :---:      |          ---: |
| 1.13   | LightGBM     | params = {
    "objective": "regression",
    "boosting": "gbdt",
    "num_leaves": 40,
    "learning_rate": 0.05,
    "feature_fraction": 0.85,
    "reg_lambda": 2,
    "metric": "rmse"
}    | 
| git diff     | git diff       | git diff      |

# Cross Validation Scores