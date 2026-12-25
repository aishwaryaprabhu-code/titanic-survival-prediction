## Model Comparison

Models Evaluated

Three approaches were evaluated for Titanic survival prediction.

Model| Accuracy
Baseline (Dummy Classifier)| 61.45%
Logistic Regression| 80.45%
Decision Tree| 78.77%

Evaluation Details

1. Baseline Model

- Model: Dummy Classifier
- Strategy: Most frequent class
- Accuracy: 61.45%

This model provides a basic benchmark for comparison.

2. Logistic Regression

- Accuracy: 80.45%
- Survival (class 1) F1-score: 0.73
- Survival (class 1) Recall: 0.68

3. Decision Tree

- Accuracy: 78.77%
- Survival (class 1) F1-score: 0.72
- Survival (class 1) Recall: 0.72

Final Model Selection

Logistic Regression was selected for generating the final test predictions because it achieved the highest validation accuracy and slightly better overall F1 performance.

The Decision Tree had slightly higher recall for the survival class.

Kaggle Submission

- Final model: Logistic Regression
- Predictions generated: 418 passengers
- Public leaderboard score: 0.77033
