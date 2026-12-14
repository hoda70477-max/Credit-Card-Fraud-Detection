
# Diabetes Prediction using Support Vector Machine (SVM)

## Project Overview
This project develops a machine learning classification model
to predict diabetes using the PIMA Indians Diabetes Dataset.

## Dataset
- 768 records
- 8 input features
- 1 target column: Outcome
- 0: No Diabetes
- 1: Diabetes

## Data Preprocessing
- Inspected zero values in medical measurements.
- Replaced invalid zero values with missing values.
- Applied median imputation.
- Applied StandardScaler.
- Split the dataset into training and testing sets (80/20).

## Model
- Algorithm: Support Vector Classifier (SVC)
- Kernel: Linear
- Hyperparameter tuning using GridSearchCV
- Best C: 0.01
- Best class_weight: balanced

## Final Model Results

| Metric | Score |
|---|---:|
| Accuracy | 72.73% |
| Precision | 59.38% |
| Recall | 70.37% |

### Confusion Matrix

| | Predicted No Diabetes | Predicted Diabetes |
|---|---:|---:|
| Actual No Diabetes | 74 | 26 |
| Actual Diabetes | 16 | 38 |

See `results/confusion_matrix.png` for the visualization.

## Custom Prediction
The project includes a function that accepts raw patient measurements
and returns a predicted class.

## Project Files
- `diabetes_prediction.ipynb`: Executed notebook
- `diabetes_svm_model.pkl`: Saved trained model
- `diabetes.csv`: Dataset
- `requirements.txt`: Required Python libraries
- `results/`: Evaluation results and confusion matrix

## How to Run
1. Clone this repository.
2. Install dependencies:
   `pip install -r requirements.txt`
3. Open and run the notebook.

## Limitations
This project is for educational purposes only.
Its predictions are not medical diagnoses.
