# Model Comparison

We evaluated three models to predict Titanic passenger survival.

## Model Performance

| Model | Accuracy |
|---|---:|
| Baseline (Dummy Classifier) | 61.45% |
| Logistic Regression | 80.45% |
| Decision Tree | 78.77% |

## Evaluation

### 1. Baseline Model
- Model: Dummy Classifier
- Strategy: Most frequent class
- Accuracy: 61.45%

### 2. Logistic Regression
- Accuracy: 80.45%
- Survival F1-score: 0.73
- Survival Recall: 0.68

### 3. Decision Tree
- Accuracy: 78.77%
- Survival F1-score: 0.72
- Survival Recall: 0.72

## Final Model Selection

Logistic Regression was selected for final predictions because it achieved the highest validation accuracy and slightly better overall F1 performance.

Decision Tree achieved slightly higher recall for the survival class.

## Kaggle Submission Results

- Selected Model: Logistic Regression
- Predictions Generated: 418
- Kaggle Public Score: 0.77033

