
# Data Pipeline Documentation

## Pipeline Stages

| Stage | Purpose | Input | Output |
|---|---|---|---|
| Collect | Obtain raw Iris data | sklearn Iris dataset | iris_raw.csv |
| Preprocess | Clean data | iris_raw.csv | iris_preprocessed.csv |
| Feature Engineering | Create useful features | iris_preprocessed.csv | iris_features.csv |
| Validate | Check schema, nulls and ranges | iris_features.csv | Validation result |

## Pipeline Flow

```text
Collect
   |
   v
Preprocess
   |
   v
Feature Engineering
   |
   v
Validate
```

## Stage 1: Data Collection

Purpose:
Collect the Iris dataset using sklearn.

Input:
Sklearn Iris dataset.

Output:
data/raw/iris_raw.csv

## Stage 2: Data Preprocessing

Purpose:
Remove duplicate records, handle missing values and correct data types.

Input:
data/raw/iris_raw.csv

Output:
data/processed/iris_preprocessed.csv

## Stage 3: Feature Engineering

Purpose:
Create sepal_area, petal_area, sepal_to_petal_length_ratio and petal_length_bin.

Input:
data/processed/iris_preprocessed.csv

Output:
data/processed/iris_features.csv

## Stage 4: Data Validation

Purpose:
Check expected columns, null values, valid species and numeric ranges.

Input:
data/processed/iris_features.csv

Output:
Validation result.

## DVC Automation

The dvc.yaml file defines the dependencies and outputs of all four stages.

The dvc repro command executes the pipeline automatically.

The dvc.lock file records the pipeline state and hashes.

The dvc push command uploads tracked data to remote storage.
