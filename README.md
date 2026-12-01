# Bank Marketing Subscription Prediction

## Project Goal

This project uses traditional machine learning to predict whether a bank customer will subscribe to a term deposit.

## Dataset

- Source: [UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank%2Bmarketing)
- File used: `data/raw/bank-full.csv`
- Target: `y` (`yes` = subscribed, `no` = did not subscribe)
- Dataset size: 45,211 rows and 17 columns

## Prediction Scenario

This project assumes the prediction is made before a marketing call. The `duration` feature is excluded because it records the length of a completed call and would not be available before the call.

## Project Notebook

See [01_data_overview.ipynb](notebooks/01_data_overview.ipynb) for data inspection, exploratory analysis, preprocessing, model comparison, and evaluation.

## Workflow

- Inspect data quality and explore feature relationships
- Split the data into stratified training and test sets
- Preprocess numeric and categorical features in a scikit-learn pipeline
- Compare a majority-class baseline, logistic regression, and random forest
- Use 5-fold stratified cross-validation on the training set
- Evaluate the selected model once on the held-out test set

## Cross-Validation Results

Results below are mean scores from 5-fold stratified cross-validation on the training set. Precision, recall, and F1 refer to the `yes` class.

| Model | Precision (yes) | Recall (yes) | F1 (yes) | PR-AUC |
|---|---:|---:|---:|---:|
| Dummy baseline | 0.000 | 0.000 | 0.000 | 0.117 |
| Logistic Regression | 0.266 | 0.622 | 0.373 | 0.398 |
| Random Forest | 0.434 | 0.515 | 0.471 | 0.441 |

## Final Test Results

The random forest was evaluated on the held-out test set using the default classification threshold of 0.5.

| Metric | Score |
|---|---:|
| Accuracy | 0.865 |
| Precision (yes) | 0.438 |
| Recall (yes) | 0.535 |
| F1 (yes) | 0.482 |

The confusion matrix contained 7,259 true negatives, 726 false positives, 492 false negatives, and 566 true positives.

## Interpretation

The random forest achieved higher cross-validation F1 and PR-AUC than logistic regression, while logistic regression had higher recall. The random forest's test accuracy was 0.865, below the 0.883 majority-class accuracy baseline, but it identified some customers who subscribed. Whether this trade-off is useful depends on the cost of missed subscribers versus unnecessary calls.

## Tools

- Python
- pandas
- scikit-learn
- Matplotlib
- seaborn
- Jupyter Notebook
- VS Code
- GitHub Desktop

## Limitations and Next Steps

- The dataset represents marketing campaigns from one Portuguese banking institution.
- Some categorical values are recorded as `unknown`.
- The useful classification threshold depends on the marketing team's call capacity and error costs.
- Further work could include threshold analysis, model calibration, and testing on newer data.

## Project Status

Initial data analysis, model comparison, and held-out test evaluation are complete.

## Dataset Attribution

Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. [https://doi.org/10.24432/C5K306](https://doi.org/10.24432/C5K306)

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).