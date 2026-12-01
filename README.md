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

See [01_data_overview.ipynb](notebooks/01_data_overview.ipynb) for data inspection, exploratory analysis, preprocessing, model comparison, threshold analysis, and evaluation.

## Workflow

- Inspect data quality and explore feature relationships
- Split the data into stratified training and test sets
- Preprocess numeric and categorical features in a scikit-learn pipeline
- Compare a majority-class baseline, logistic regression, and random forest
- Use 5-fold stratified cross-validation on the training set
- Analyze threshold trade-offs using out-of-fold training predictions
- Evaluate the selected model on the held-out test set
- Inspect feature importance with permutation importance

## Cross-Validation Results

Results below are mean scores from 5-fold stratified cross-validation on the training set. Precision, recall, and F1 refer to the `yes` class.

| Model | Precision (yes) | Recall (yes) | F1 (yes) | PR-AUC |
|---|---:|---:|---:|---:|
| Dummy baseline | 0.000 | 0.000 | 0.000 | 0.117 |
| Logistic Regression | 0.266 | 0.622 | 0.373 | 0.398 |
| Random Forest | 0.434 | 0.515 | 0.471 | 0.441 |

## Final Test Results

The random forest was evaluated on the held-out test set using a classification threshold of 0.5.

| Metric | Score |
|---|---:|
| Accuracy | 0.865 |
| Precision (yes) | 0.438 |
| Recall (yes) | 0.535 |
| F1 (yes) | 0.482 |

The confusion matrix contained 7,259 true negatives, 726 false positives, 492 false negatives, and 566 true positives.

The test accuracy is below the 0.883 majority-class baseline, but the random forest identifies some customers who subscribe. Logistic regression had higher cross-validation recall, while the random forest had higher cross-validation precision, F1, and PR-AUC.

## Feature Importance

Permutation importance on the test data ranked `month`, `poutcome`, and `contact` as the features with the largest effect on PR-AUC when shuffled. These values describe how this fitted model relies on the features; they do not show that the features cause subscription outcomes.

## Threshold Analysis

Thresholds were compared using out-of-fold predictions from 5-fold cross-validation on the training set. The test set was not used to select a threshold.

Among the five candidate thresholds evaluated, 0.5 had the highest F1 score (0.471), with precision of 0.434, recall of 0.515, and 13.9% of customers classified as potential subscribers.

At a threshold of 0.3, recall rose to 0.727 while precision fell to 0.253; 33.7% of customers were classified as potential subscribers. At 0.6, precision rose to 0.499 while recall fell to 0.418; 9.8% were classified as potential subscribers.

The practical threshold depends on call capacity and the relative cost of missed subscribers versus unnecessary calls.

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
- The useful decision threshold depends on business costs and call capacity.
- Further work could include probability calibration, validation on newer data, and deployment.

## Project Status

Initial data analysis, model comparison, threshold analysis, feature-importance analysis, and held-out test evaluation are complete.

## Dataset Attribution

Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. [https://doi.org/10.24432/C5K306](https://doi.org/10.24432/C5K306)

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).