# RESULTS

## Dataset

Breast Cancer Wisconsin Dataset (scikit-learn)

## Evaluation Metric

ROC-AUC

## Baseline Model

Decision Tree Classifier

Baseline ROC-AUC: **0.9157**

## Candidate Models

| Model               | ROC-AUC |
| ------------------- | ------: |
| Logistic Regression |  0.9935 |
| Decision Tree       |  0.9031 |
| Random Forest       |  0.9875 |

## Tuned Model

Model: Random Forest Classifier

Best Parameters:

* n_estimators = 100
* max_depth = 5
* min_samples_split = 2

Cross-Validation ROC-AUC: **0.9889**

Test ROC-AUC: **0.9934**

## Improvement

Baseline ROC-AUC: **0.9157**

Tuned ROC-AUC: **0.9934**

Improvement: **7.77 percentage points**

## Conclusion

The tuned Random Forest model significantly outperformed the baseline Decision Tree classifier. Hyperparameter tuning using GridSearchCV improved the model's ability to distinguish between the two classes while maintaining strong cross-validation performance. The project demonstrates a rigorous evaluation workflow by using cross-validation for tuning and evaluating the final tuned model on the held-out test set.