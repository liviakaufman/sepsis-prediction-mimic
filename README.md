# MIMIC-III Sepsis Prediction Model
This project utilizes the MIMIC-III clinical database to predict sepsis in ICU patients using an ensemble machine learning approach.

## Key Features
* **BigQuery Integration:** Efficiently queried large-scale clinical data.
* **Feature Engineering:** Developed custom clinical trajectories like `lactate_worsening`.
* **Model Ensemble:** Weighted combination of Random Forest, Gradient Boosting, and Logistic Regression.
* **Statistical Rigor:** 95% Confidence Intervals calculated via Bootstrapping.

## Performance
* **Accuracy:** 90% Recall at optimized threshold.
* **F1 Improvement:** Outperformed standard clinical baselines (SIRS/qSOFA) by over 15%.