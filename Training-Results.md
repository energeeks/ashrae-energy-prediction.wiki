This page serves for sharing and documenting different training approaches.
It is split into a Submission section for training with 100% of training data and a CV-section.

# Submission Scores

***

SCORE = 1.11
MODEL = LightGBM 2-Fold
params = {
    "objective": "regression",
    "boosting": "gbdt",
    "num_leaves": 40,
    "learning_rate": 0.05,
    "feature_fraction": 0.85,
    "reg_lambda": 2,
    "metric": "rmse"
}
TRAINING = 2000/500 rds, no early stopping (2k rds better position in lb)
FEATURES = NO OHE/Circular; Dropped: Wind cols, seapressure; 

***

SCORE = 1.36
MODEL = LightGBM BY METER
params = {
    "objective": "regression",
    "boosting": "gbdt",
    "num_leaves": 40,
    "learning_rate": 0.05,
    "feature_fraction": 0.85,
    "reg_lambda": 2,
    "metric": "rmse"
}
TRAINING = 500 rds, no early stopping
FEATURES = NO OHE/Circular; Dropped: Wind cols, seapressure; 

***