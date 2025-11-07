# 🎯 Bank Marketing Campaign Prediction

This project predicts whether a bank client will **subscribe to a term deposit** after a marketing campaign using machine learning models (Decision Tree, Random Forest, AdaBoost, and XGBoost).  

The notebook includes full **data exploration, preprocessing, training, evaluation, and model comparison** with visual insights and professional documentation.

---

## 📂 Project Overview

**Goal:**  
Help the bank identify potential customers who are likely to subscribe, optimizing marketing resources and improving conversion rates.

**Models Implemented:**
- Decision Tree (baseline)
- Random Forest
- AdaBoost (with hyperparameter tuning)
- XGBoost (with hyperparameter tuning)

---

## 🧠 Methodology

1. **Data Preprocessing**
   - Label encoding of categorical features
   - Train/test split (75% / 25%)
   - Focus on class imbalance through metric selection (recall, F1)

2. **Model Training**
   - Baseline models: Decision Tree, Random Forest
   - Boosting models: AdaBoost and XGBoost tuned via `RandomizedSearchCV`

3. **Evaluation**
   - Metrics: Precision, Recall, F1-score, Accuracy
   - Confusion matrices (dark-themed)
   - Comparative performance charts:
     - Subscribers (Precision/Recall/F1)
     - Overall Accuracy vs Weighted F1

---

## 📊 Results Summary

| Model | Accuracy | Precision (Yes) | Recall (Yes) | F1 (Yes) | Weighted F1 |
|--------|-----------|----------------|---------------|-----------|--------------|
| Decision Tree | 0.92 | 0.68 | 0.52 | 0.59 | 0.91 |
| Random Forest | 0.92 | 0.72 | 0.48 | 0.57 | 0.91 |
| AdaBoost (Tuned) | 0.91 | 0.68 | 0.33 | 0.44 | 0.89 |
| **XGBoost (Tuned)** | **0.92** | **0.70** | **0.56** | **0.62** | **0.92** |

**Best Model:** `XGBoost (Tuned)`  
- Achieves strong balance between recall (catching true subscribers) and overall accuracy.  
- Robust to class imbalance with `scale_pos_weight` parameter.

---

## 🧩 Repository Structure

