
**Model Overview**
| Model            | Type              | Purpose                           | Key Strength                    |
| ---------------- | ----------------- | --------------------------------- | ------------------------------- |
| Decision Tree    | Baseline          | Simple, interpretable model       | Easy to visualize and explain   |
| Random Forest    | Ensemble          | Improve accuracy & generalization | Handles nonlinearity well       |
| AdaBoost (Tuned) | Boosting Ensemble | Focuses on difficult cases        | Good precision on minority      |
| XGBoost (Tuned)  | Advanced Boosting | Balances precision & recall       | Best minority class performance |


**Training Setup**

1. rain/Test Split: 80% / 20%

2. Evaluation Metrics: Precision, Recall, F1-Score, Accuracy

3. Scoring focus: Recall for minority class (“yes”)

4. Random Seed: 42


**Performance Summary**

| Model               | Accuracy | Precision (Yes) | Recall (Yes) | F1 (Yes) | Weighted F1 |
| ------------------- | -------- | --------------- | ------------ | -------- | ----------- |
| Decision Tree       | 0.92     | 0.68            | 0.52         | 0.59     | 0.91        |
| Random Forest       | 0.92     | 0.72            | 0.48         | 0.57     | 0.91        |
| AdaBoost (Tuned)    | 0.91     | 0.68            | 0.33         | 0.44     | 0.89        |
| **XGBoost (Tuned)** | **0.92** | **0.70**        | **0.56**     | **0.62** | **0.92**    |


**Model Selection Justification**

`XGBoost (Tuned) chosen as the final model:`

    - Achieved best balance of recall and precision for the minority class.

    - Provides strong overall accuracy (0.92).

    - Handles class imbalance with scale_pos_weight and robust regularization.


**Explainability**

`Feature importance shows:`

    - Duration, previous campaign outcomes, and euribor3m are top predictors.

`Model explainability techniques (e.g., SHAP, permutation importance) can be applied for transparency.`


**Fairness and Limitations**

- Predictions might favor older or higher-income customers if dataset reflects such bias.

- Historical marketing outcomes may contain bias in customer targeting.

- The model does not account for evolving macroeconomic changes or new marketing channels.


**Intended Use**

- Deployed as a decision-support system to prioritize leads for term deposit campaigns.

- Should not be used for discriminatory purposes or automated rejection systems.


**Future Improvements**

- Apply SMOTE or class weighting to boost recall on minority class.

- Use SHAP to visualize feature impact per individual prediction.

- Consider LightGBM or CatBoost for potentially higher performance.

- Perform threshold optimization to better balance precision and recall.


**Responsible AI Notes**

- This model should augment human decision-making.

- Continuous retraining with updated data is recommended.

- Ethical use and compliance with GDPR/consumer privacy must be maintained.
