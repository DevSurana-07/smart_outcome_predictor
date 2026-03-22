# 🚀 Smart Outcome Predictor - Ensemble Learning Project

## 📌 Overview

This project focuses on predicting student outcomes using both
**classification** and **regression** techniques.\
It applies multiple **ensemble learning methods** to improve accuracy,
robustness, and generalization.

------------------------------------------------------------------------

## 📊 Dataset

-   Total records: 5200
-   Features: Demographic, academic, behavioral factors
-   Target variables:
    -   **Classification** → `completion_status`
    -   **Regression** → `final_score`

------------------------------------------------------------------------

## ⚙️ Workflow

### 1. Data Preprocessing

-   Handling missing values
-   Encoding categorical variables (OneHotEncoding)
-   Feature scaling (StandardScaler)
-   Train-test split (80-20)

------------------------------------------------------------------------

### 2. Models Implemented

#### 🔹 Classification Models

-   SVC (baseline)
-   Bagging Classifier
-   AdaBoost Classifier
-   XGBoost Classifier
-   LightGBM Classifier
-   Voting Classifier (Soft & Hard)

#### 🔹 Regression Models

-   SVR (baseline)
-   Bagging Regressor
-   AdaBoost Regressor
-   LightGBM Regressor

------------------------------------------------------------------------

## 📈 Evaluation Metrics

### Classification

-   Accuracy
-   Precision
-   Recall
-   F1 Score
-   ROC-AUC

### Regression

-   R² Score
-   MAE
-   RMSE

------------------------------------------------------------------------

## 🔍 Key Observations

-   **SVC vs Bagging(SVC)** → No improvement due to low variance model
-   **SVR vs Bagging(SVR)** → Similar results for same reason
-   **AdaBoost** → Initially overfitted, improved after tuning
-   **XGBoost & LightGBM** → Provided best performance
-   **Soft Voting \> Hard Voting** → Because probabilities were used

------------------------------------------------------------------------

## ⚖️ Ensemble Comparison

-   **Bagging** → Reduces variance (best for decision trees)
-   **Boosting** → Reduces bias (sequential learning)
-   **Voting** → Combines multiple models
-   **Stacking** → Learns from model outputs

------------------------------------------------------------------------

## 🏆 Final Results

### Best Classification Model

👉 XGBoost / Soft Voting (based on ROC-AUC)

### Best Regression Model

👉 LightGBM (highest R², lowest error)

------------------------------------------------------------------------

## 🛡️ Robustness Analysis

-   Checked using **train-test gap**
-   Reduced overfitting by tuning:
    -   learning_rate
    -   max_depth
    -   n_estimators

------------------------------------------------------------------------

## 🔥 Final Conclusion

-   Boosting methods outperformed bagging
-   LightGBM provided best efficiency
-   XGBoost provided best stability
-   Soft Voting improved overall prediction

------------------------------------------------------------------------

## 🧠 Key Learnings

-   Ensemble methods improve performance significantly
-   Hyperparameter tuning is crucial
-   Overfitting detection is important
-   Model comparison helps in selecting best model

------------------------------------------------------------------------

## ⚡ Tech Stack

-   Python
-   Scikit-learn
-   XGBoost
-   LightGBM
-   Pandas, NumPy, Matplotlib

------------------------------------------------------------------------

## 📌 Author

Dev
