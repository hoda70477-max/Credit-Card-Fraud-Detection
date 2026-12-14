# Credit Card Fraud Detection

## Project Overview

This project uses machine learning to detect fraudulent credit card transactions in a highly imbalanced dataset.

The main objective is to improve fraud detection, especially the recall of the positive class (fraudulent transactions), while studying the trade-off between false negatives and false positives.

## Dataset

The original dataset contains 284,807 transactions and 31 columns:
- 30 input features.
- 1 target column: `Class`.

Target values:
- `0`: Normal transaction.
- `1`: Fraudulent transaction.

After removing 1,081 duplicate records, the cleaned dataset contains 283,726 transactions:
- 283,253 normal transactions.
- 473 fraudulent transactions.

A sample of 1,000 records is included in this repository. The full original dataset is not included.

## Data Preprocessing

- Inspected missing values and duplicate records.
- Removed duplicate records.
- Used stratified train-test splitting.
- Applied StandardScaler, fitting it only on training data.
- Preserved the original class distribution in the test set.

## Models and Methodology

### 1. Baseline Model

A Logistic Regression classifier was trained on the original imbalanced training data.

### 2. Random Under-Sampling

RandomUnderSampler was applied to the training data to balance the classes.

The Logistic Regression model was then trained on the balanced data.

### 3. Threshold Tuning

The decision threshold was tuned using a separate validation set.

The selected threshold was 0.75, based on validation performance while targeting high fraud recall.

The test set was kept separate from threshold selection.

## Final Test Results

The tuned model achieved the following results at threshold 0.75:

| Metric | Score |
|---|---:|
| Accuracy | 96.97% |
| Precision | 4.63% |
| Recall | 87.37% |
| F1-Score | 8.79% |
| Average Precision | 0.4792 |
| False Positives | 1,710 |
| False Negatives | 12 |

### Confusion Matrix

| | Predicted Normal | Predicted Fraud |
|---|---:|---:|
| Actual Normal | 54,941 | 1,710 |
| Actual Fraud | 12 | 83 |

## False Negative Reduction

The baseline model produced 40 false negatives.

The tuned model produced 12 false negatives.

This represents a 70% reduction in false negatives on the test set.

However, the reduction comes with a substantial increase in false positives and a lower precision. This demonstrates the trade-off involved in optimizing fraud detection for recall.

## Visualizations

The notebook includes:
- Confusion matrices.
- Precision-Recall curves.
- False negative comparison.
- Model evaluation metrics.

## Project Files

- `Credit_Card_Fraud_Detection.ipynb`: Executed notebook containing the analysis, training, evaluation, and visualizations.
- `credit_card_fraud_sample.csv`: Sample of the dataset.
- `requirements.txt`: Required Python libraries.
- `README.md`: Project documentation.

## How to Run

1. Clone this repository.
2. Install the required dependencies:

   `pip install -r requirements.txt`

3. Open the notebook in Jupyter Notebook or Google Colab.
4. Run the notebook cells in order.

## Limitations

- The dataset is highly imbalanced.
- The tuned model has low precision, meaning it produces many false fraud alerts.
- The model is intended for educational and experimental purposes, not direct production deployment.

## Conclusion

This project demonstrates how class imbalance affects fraud detection and how under-sampling and decision-threshold tuning can improve fraud recall.

The final model reduced false negatives by 70% compared with the baseline model on the test set, while highlighting the trade-off between detecting more fraud cases and generating false alarms.
