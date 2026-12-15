# Week 4 – Improve and Present

## Overview
This week focuses on improving and evaluating the Decision Tree model developed using the Titanic dataset. Different techniques were tested to compare model performance and identify important features.

## Objectives
- Improve the existing Decision Tree model.
- Apply hyperparameter tuning using GridSearchCV.
- Perform feature engineering by creating a FamilySize feature.
- Identify important features using feature importance.
- Compare model accuracy and present the results.

## Methods Used
1. **Original Decision Tree:** Used as the baseline model.
2. **Hyperparameter Tuning:** GridSearchCV was used to find suitable model parameters.
3. **Feature Engineering:** Created a new feature called FamilySize using SibSp + Parch + 1.
4. **Feature Importance:** Identified the features that contributed most to the model's predictions.

## Model Performance

| Model | Accuracy |
|---|---:|
| Original Decision Tree | 82.68% |
| Tuned Decision Tree | 78.21% |
| Tuned Decision Tree + FamilySize | 76.54% |

## Key Findings
- The Original Decision Tree achieved the highest accuracy of 82.68%.
- Hyperparameter tuning did not improve test accuracy.
- Adding the FamilySize feature also did not improve test accuracy.
- Feature importance was used to identify the most influential features.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Files Included
- `WEEK_4_IMPROVE_AND_PRESENT.ipynb` – Google Colab notebook.
- `Titanic-Dataset.csv` – Dataset used for model training and evaluation.

## Conclusion
The experiments helped compare different model improvement techniques. The original Decision Tree performed better than the tuned models on the test dataset.

**Internship:** Machine Learning Winter Internship
