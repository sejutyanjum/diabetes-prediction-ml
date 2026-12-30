# Diabetes Prediction Using Machine Learning

## Project Overview

This project focuses on predicting diabetes using machine learning classification algorithms. The goal is to compare different models, evaluate their performance, and identify the most suitable model for diabetes prediction.

Five classification algorithms were implemented and evaluated:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- Decision Tree
- K-Nearest Neighbors (KNN)

## Dataset

The project uses the Pima Indians Diabetes Dataset.
Source: https://raw.githubusercontent.com/RazanAldhafian/Pima-Indians-Diabetes/main/diabetes.csv

- **Total records:** 768
- **Features:** 8
- **Target variable:** Outcome
  - 0 – Non-diabetic
  - 1 – Diabetic

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow

1. Data loading and exploration
2. Data preprocessing
3. Train-test splitting
4. Feature scaling using StandardScaler where required
5. Model building using pipelines
6. Hyperparameter tuning using GridSearchCV and RandomizedSearchCV
7. Stratified K-Fold cross-validation
8. Model evaluation and comparison
9. ROC curve visualization
10. Saving the selected model using Joblib

## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Classification Report

### Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7532 | 0.6491 | 0.6727 | 0.6607 | 0.8143 |
| Random Forest | 0.7273 | 0.6102 | 0.6545 | 0.6316 | 0.8261 |
| SVM | 0.7143 | 0.6078 | 0.5636 | 0.5849 | 0.7704 |
| Decision Tree | 0.7078 | 0.5641 | 0.8000 | 0.6617 | 0.8005 |
| KNN | 0.6818 | 0.5652 | 0.4727 | 0.5149 | 0.7601 |

## Best Model Selection

The Decision Tree model was selected as the final model because it achieved the highest recall score of **0.80** for the diabetic class (class 1).

It also produced the lowest number of false negatives (11), making it a suitable choice for this project, where identifying diabetic cases is a priority.

However, it also produced a relatively high number of false positives (34). This highlights the trade-off between recall and precision.

## Model Saving

The selected Decision Tree model was saved using Joblib.

## Future Improvements

- Perform additional feature engineering.
- Explore feature selection techniques.
- Experiment with different classification thresholds.
- Apply additional hyperparameter tuning.
- Evaluate model performance on external datasets.

## Disclaimer

This project is developed for educational and learning purposes only. The model is not clinically validated and should not be used as a substitute for professional medical diagnosis or advice.
