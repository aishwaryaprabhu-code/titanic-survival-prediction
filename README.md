# Titanic Survival Prediction

Predicting whether a passenger survived the Titanic, using machine learning. I built this to practise the full workflow: loading data, cleaning it, splitting it, building a baseline, training models and evaluating them honestly.

## Goal
Given a passenger's class, sex, age, fare and family size, predict whether they survived (a classification problem).

## Dataset
- Titanic passenger data ([source and number of rows]).
- Label: `Survived`. Features: `Pclass`, `Sex`, `Age`, `Fare`, and `FamilySize` (SibSp + Parch + 1).

## Approach
1. Checked missing values and survival rates by sex and class.
2. Filled missing `Age` and `Fare` with the median, built `FamilySize`, and encoded `Sex` as 0 or 1.
3. Split the data: 80 percent train and 20 percent test, stratified.
4. Built a baseline that always guesses the most common answer.
5. Trained logistic regression and a decision tree.
6. Checked overfitting by varying the tree depth.
7. Evaluated with a confusion matrix, precision, recall and 5-fold cross-validation.

## Results
| Model | Test accuracy |
|---|---|
| Baseline (always the most common answer) | [x] |
| Logistic regression | [x] |
| Decision tree (max depth [x]) | [x] |

5-fold cross-validation (logistic regression): [x].

![Test accuracy](accuracy.png)

## What I found
- [Which features mattered most, in one or two sentences.]
- [What the depth experiment showed about overfitting.]
- [Anything surprising about the data.]

## Limitations
- Small dataset, so scores vary between splits.
- Simple feature engineering, and only two models.
- [Any problem you noticed, for example if the data was too easy.]

## How to run
1. Open `titanic_survival.ipynb` in Google Colab (or Kaggle).
2. Upload the data file, or use the seaborn version of the data.
3. Run all cells.

**Libraries:** pandas, numpy, scikit-learn, matplotlib, seaborn.

## What I learned
- [Three things, in your own words.]

## Next steps
- Try a random forest, and tune the settings.
- Try other features, such as a title extracted from the name.
- Build a small web app for predictions.

## Author
Aishwarya P, B.Tech CSE (AI and ML), SRM University AP.
