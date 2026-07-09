# Classifier Tuning to Beat a Baseline by 5 Points

## Project Overview

This project builds a machine learning classifier using the Breast Cancer Wisconsin dataset from scikit-learn. A Decision Tree classifier is used as the baseline model, followed by a comparison with Logistic Regression and Random Forest. The Random Forest model is then tuned using GridSearchCV to improve ROC-AUC performance.

## Technologies Used

* Python
* pandas
* NumPy
* matplotlib
* scikit-learn

## Models Compared

* Decision Tree (Baseline)
* Logistic Regression
* Random Forest
* Tuned Random Forest

## Evaluation Metric

ROC-AUC

## Best Hyperparameters

* n_estimators = 100
* max_depth = 5
* min_samples_split = 2

## Final Results

* Baseline ROC-AUC: **0.9157**
* Tuned Random Forest ROC-AUC: **0.9934**
* Improvement: **7.77 percentage points**

## Repository Structure

```
Classifier-Tuning-ROC-AUC/
│
├── notebook.ipynb
├── README.md
├── RESULTS.md
├── requirements.txt
```