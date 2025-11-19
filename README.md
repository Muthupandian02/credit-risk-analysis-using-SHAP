
 Project Description: Credit Risk Prediction Using XGBoost and SHAP

This project explores the challenge of predicting credit default risk using machine learning. The dataset used is the UCI Credit Card dataset, which contains customer financial behavior and repayment history. The goal is to build a reliable model that not only predicts default risk but also explains its decisions in a transparent way.

Data Preparation
The dataset was cleaned and preprocessed to ensure quality inputs for modeling. This included:
- Dropping irrelevant columns like `ID`
- Scaling numerical features
- Engineering new features such as age bins
- Handling class imbalance using stratified sampling

Model Training
We used the **XGBoost classifier**, known for its performance on structured data. Hyperparameters like `max_depth`, `learning_rate`, and `n_estimators` were tuned to improve accuracy. The model was evaluated using multiple metrics:
- Accuracy
- Precision
- Recall
- F1 Score
- ROC AUC

These metrics helped assess both the correctness and robustness of the predictions.

Model Interpretability with SHAP
To make the model’s decisions understandable, we applied **SHAP (SHapley Additive exPlanations)**:
- **Global explanations** were generated using summary and dependency plots to identify the most influential features.
- **Local explanations** were created using force plots for two contrasting cases — one customer predicted to default, and another predicted not to.

This dual-level interpretability ensures that the model is not a black box and can be trusted in real-world financial applications.

Insights and Governance
We compared SHAP explanations with XGBoost’s built-in feature importance to highlight the value of individualized insights. SHAP provides a more nuanced understanding of why each prediction was made, which is essential for fairness and accountability in credit decisions.
