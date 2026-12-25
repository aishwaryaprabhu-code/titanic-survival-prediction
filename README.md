# 🚢 Titanic Survival Prediction

An end-to-end machine learning classification project.

## 📌 Overview

This project predicts whether a passenger survived the Titanic disaster using machine learning. Passenger information such as age, sex, passenger class, fare, and family size was used to build classification models.

The project covers the complete machine learning workflow, from data exploration and preprocessing to model evaluation and Kaggle submission.

## 🎯 Problem Statement

Predict passenger survival based on personal and travel-related information.

- `0`: Did not survive
- `1`: Survived

## 📂 Dataset

The dataset was obtained from the [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic). The original competition data was used to prepare the working datasets for this project.

| Dataset  | Records | Purpose                  |
|----------|---------|--------------------------|
| Training | 891     | Model training and validation |
| Test     | 418     | Final predictions        |

The target variable is `Survived`, which is available in the training dataset.

## 🛠️ Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## ⚙️ Workflow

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

## 📊 Exploratory Data Analysis

Important observations:

- Female passengers had a higher survival rate than male passengers.
- First-class passengers had a higher survival rate than passengers in other classes.

**Survival Distribution**

![Survival Distribution](Images/survival_distribution.png)

**Survival by Gender**

![Survival by Gender](Images/survival_by_gender.png)

**Survival by Passenger Class**

![Survival by Class](Images/survival_by_class.png)

## 🔧 Data Preprocessing

- Numerical missing values were handled using median imputation.
- Categorical missing values were handled using most-frequent imputation.
- Categorical features were converted using one-hot encoding.
- `ColumnTransformer` and Scikit-learn `Pipeline` were used to organize preprocessing and model training.

## 🧠 Feature Engineering

Two additional features were created:

| Feature     | Description                                      |
|-------------|--------------------------------------------------|
| `FamilySize` | Total number of family members travelling together |
| `IsAlone`    | Indicates whether a passenger was travelling alone |

FamilySize = SibSp + Parch + 1

IsAlone    = 1 if FamilySize == 1, otherwise 0

## 🤖 Model Evaluation

Three approaches were evaluated on the validation dataset.

| Model                       | Accuracy |
|-----------------------------|----------|
| Baseline (Dummy Classifier) | 61.45%   |
| Logistic Regression         | 80.45%   |
| Decision Tree               | 78.77%   |

**Additional Metrics**

| Metric            | Logistic Regression | Decision Tree |
|-------------------|---------------------|---------------|
| Survival F1-score | 0.73                | 0.72          |
| Survival Recall   | 0.68                | 0.72          |

**Model Selection**

Logistic Regression was selected for final predictions because it achieved the highest validation accuracy and slightly better overall F1 performance. Decision Tree achieved slightly higher recall for the survival class.

## 🏆 Kaggle Submission

The selected Logistic Regression model generated predictions for all 418 passengers in the competition test dataset.

| Detail                   | Result              |
|--------------------------|---------------------|
| Selected Model           | Logistic Regression |
| Predictions              | 418                 |
| Submission Status        | Complete            |
| Public Leaderboard Score | 0.77033             |

**Kaggle Leaderboard Result**

![Kaggle Submission Score](Results/Kaggle_score.png)

[View Kaggle Competition](https://www.kaggle.com/competitions/titanic)

## 📁 Project Structure

```text
titanic-survival-prediction/
├── README.md
├── requirements.txt
├── Notebooks/
│   └── titanic_survival_prediction.ipynb
├── Images/
│   ├── survival_distribution.png
│   ├── survival_by_gender.png
│   └── survival_by_class.png
├── Results/
│   ├── model_comparison.md
│   └── Kaggle_score.png
└── submissions/
    └── submission.csv
```

## 🚀 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/aishwaryaprabhu-code/titanic-survival-prediction.git
   cd titanic-survival-prediction
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Download the dataset from the [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic).

4. Open and run the notebook using Jupyter Notebook or Kaggle Notebooks.

## 📚 Key Learnings

- Understanding the complete machine learning workflow
- Performing EDA and data preprocessing
- Handling missing values and categorical features
- Creating meaningful features
- Building preprocessing pipelines
- Training and comparing classification models
- Evaluating models using multiple metrics
- Generating predictions for a Kaggle competition

## 🔮 Future Improvements

- Experiment with additional classification algorithms
- Perform hyperparameter tuning
- Explore additional feature engineering techniques
- Improve model performance through further experimentation

---

**Project Type:** Binary Classification | **Domain:** Machine Learning | **Platform:** Kaggle

Built as my first end-to-end machine learning project, focusing on understanding and implementing the complete workflow.

    
    
