🚢 Titanic Survival Prediction

An End-to-End Machine Learning Classification Project

"Python" (https://img.shields.io/badge/Python-3.x-blue?logo=python) "Pandas" (https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas) "Scikit-learn" (https://img.shields.io/badge/Scikit--learn-ML-orange?logo=scikitlearn) "Kaggle" (https://img.shields.io/badge/Kaggle-Competition-20BEFF?logo=kaggle)

📌 Overview

This project focuses on predicting whether a passenger survived the Titanic disaster using Machine Learning. Passenger information such as age, sex, passenger class, fare and family size was used to build classification models.

The project covers the complete ML workflow, from data exploration and preprocessing to model evaluation and Kaggle submission.

🎯 Problem Statement

Predict passenger survival based on personal and travel-related information.

- "0" – Did not survive
- "1" – Survived

📂 Dataset

The dataset was obtained from the "Kaggle Titanic Competition" (https://www.kaggle.com/competitions/titanic). The original competition data was used to prepare the working datasets for this project.

Dataset| Records| Purpose
Training| 891| Model training and validation
Test| 418| Final predictions

The target variable is "Survived", available in the training dataset.

🛠️ Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

⚙️ Workflow

1. Data loading and exploration
2. Missing value analysis
3. Exploratory Data Analysis (EDA)
4. Data preprocessing
5. Feature engineering
6. Train-validation split
7. Baseline model creation
8. Model training and comparison
9. Model evaluation
10. Final predictions and Kaggle submission

📊 Exploratory Data Analysis

Important observations:

- Female passengers had a higher survival rate than male passengers.
- First-class passengers had a higher survival rate than other classes.

Visualizations

Survival Distribution

"Survival Distribution" (images/survival_distribution.png)

Survival by Gender

"Survival by Gender" (images/survival_by_gender.png)

Survival by Passenger Class

"Survival by Class" (images/survival_by_class.png)

🔧 Data Preprocessing

- Numerical missing values were handled using median imputation.
- Categorical missing values were handled using most-frequent imputation.
- Categorical features were converted using One-Hot Encoding.
- "ColumnTransformer" and Scikit-learn "Pipeline" were used to organize preprocessing and model training.

🧠 Feature Engineering

Two additional features were created:

Feature| Description
"FamilySize"| Total family members travelling together
"IsAlone"| Indicates whether a passenger was travelling alone

"FamilySize = SibSp + Parch + 1"

"IsAlone = 1" when FamilySize is 1, otherwise "0".

🤖 Model Evaluation

Three approaches were evaluated on the validation dataset.

Model| Accuracy
Baseline (Dummy Classifier)| 61.45%
Logistic Regression| 80.45%
Decision Tree| 78.77%

Additional Metrics

Metric| Logistic Regression| Decision Tree
Survival F1-score| 0.73| 0.72
Survival Recall| 0.68| 0.72

Model Selection

Logistic Regression was selected for final predictions because it achieved the highest validation accuracy and slightly better overall F1 performance. Decision Tree achieved slightly higher recall for the survival class.

🏆 Kaggle Submission

The selected Logistic Regression model generated predictions for all 418 passengers in the competition test dataset.

Detail| Result
Selected Model| Logistic Regression
Predictions| 418
Submission Status| Complete
Public Leaderboard Score| 0.77033

"Kaggle Score" (results/kaggle_score.png)

"View Kaggle Competition" (https://www.kaggle.com/competitions/titanic)

📁 Project Structure

titanic-survival-prediction/
├── README.md
├── requirements.txt
├── notebooks/
│   └── titanic_survival_prediction.ipynb
├── images/
│   ├── survival_distribution.png
│   ├── survival_by_gender.png
│   └── survival_by_class.png
├── results/
│   ├── model_comparison.md
│   └── kaggle_score.png
└── submissions/
    └── submission.csv

🚀 How to Run

1. Clone this repository:
   "git clone YOUR_GITHUB_REPOSITORY_URL"
2. Install dependencies:
   "pip install -r requirements.txt"
3. Download the dataset from the Kaggle competition.
4. Open and run the notebook using Jupyter Notebook or Kaggle Notebooks.

📚 Key Learnings

- Understanding the complete Machine Learning workflow.
- Performing EDA and data preprocessing.
- Handling missing values and categorical features.
- Creating meaningful features.
- Building preprocessing pipelines.
- Training and comparing classification models.
- Evaluating models using multiple metrics.
- Generating predictions for a Kaggle competition.

🔮 Future Improvements

- Experiment with additional classification algorithms.
- Perform hyperparameter tuning.
- Explore additional feature engineering techniques.
- Improve model performance through further experimentation.

---

Project Type: Binary Classification | Domain: Machine Learning | Platform: Kaggle

Built as my first end-to-end Machine Learning project, focusing on understanding and implementing the complete workflow.
