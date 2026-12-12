# Climate Risk and Health Prediction

An end-to-end machine learning project exploring the relationship between climate, demographic characteristics, and climate-sensitive health outcomes.

The project covers data exploration, preprocessing, feature engineering, model development, evaluation, and hyperparameter optimisation.

## Project Objectives

- Explore climate and demographic data to identify meaningful patterns.
- Prepare and transform features for machine learning.
- Compare multiple classification algorithms.
- Optimise model performance using cross-validation.
- Evaluate predictive performance using classification metrics.

## Dataset Overview

The dataset contains climate, geographic, and demographic variables.

Key features include:

- Age
- Gender
- Geographic location and zone
- Average, maximum, and minimum temperature
- Precipitation
- Latitude and longitude
- Temperature range

**Target variable:** `is_climate_sensitive`

## Methodology

The project follows a structured machine learning workflow:

1. **Exploratory Data Analysis (EDA):** Examining distributions, relationships, class balance, and potential data-quality issues.
2. **Data Preprocessing:** Checking missing values, duplicates, and data consistency.
3. **Feature Engineering:** Creating additional predictive features, including temperature range.
4. **Data Transformation:** Preparing numerical and categorical variables for modelling.
5. **Model Development:** Training and comparing Logistic Regression, Random Forest, and Extra Trees classifiers.
6. **Model Evaluation:** Assessing performance using accuracy, precision, recall, F1-score, and ROC-AUC.
7. **Hyperparameter Optimisation:** Applying RandomizedSearchCV with stratified five-fold cross-validation.

## Model Evaluation

The Random Forest classifier was selected for hyperparameter optimisation.

| Metric | Baseline Random Forest | Optimised Random Forest |
|---|---:|---:|
| Accuracy | 71.43% | 73.17% |
| Precision | 74.36% | 78.62% |
| Recall | 85.61% | 80.73% |
| F1-score | 79.59% | 79.66% |
| ROC-AUC | 74.26% | 76.37% |

### Hyperparameter Optimisation

The best parameters identified through RandomizedSearchCV were:

- `n_estimators`: 200
- `max_depth`: 12
- `min_samples_split`: 10
- `min_samples_leaf`: 4
- `max_features`: 0.7

Cross-validation ROC-AUC: **75.98%**

### Key Findings

- The optimised Random Forest improved accuracy, precision, F1-score, and ROC-AUC compared with the baseline.
- Recall decreased, indicating a trade-off between identifying positive cases and overall predictive performance.
- The optimised model achieved a validation ROC-AUC of 76.37%.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
climate-risk-health-prediction/
│
├── notebooks/
│   └── Climate_Risk_and_Health_Prediction.ipynb
│
├── results/
│   └── submission.csv
│
├── README.md
├── requirements.txt
└── LICENSE
```

## Limitations

- Evaluation metrics are based on a validation dataset.
- The test dataset does not contain ground-truth labels available for independent performance evaluation.
- Model performance may vary across geographic and demographic groups.
- Predictions should not be interpreted as medical diagnoses or definitive assessments of individual health risk.

## Future Improvements

- Investigate additional climate and health indicators.
- Explore alternative classification algorithms.
- Improve model interpretability through feature-importance analysis.
- Evaluate performance across different geographic and demographic groups.
- Explore more advanced optimisation techniques.

## Author

**Samuel Tadesse**

GitHub: [@sami36996](https://github.com/sami36996)

---

This project was developed as part of a practical machine learning assignment.
