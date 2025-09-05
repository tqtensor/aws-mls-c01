# Classification & Regression Applications

## Core Knowledge & Implementation Details

- **Classification vs. Regression:**
  - **Classification** is used when the target variable is categorical (e.g., churn/no churn, fraud/not fraud, defect type). AWS services: Amazon SageMaker (built-in algorithms: XGBoost, Linear Learner, Image Classification), Amazon Rekognition (image classification).
  - **Regression** is used for predicting continuous numerical values (e.g., number of units to produce, rental rates). AWS services: Amazon SageMaker (Linear Learner, XGBoost), Amazon Forecast (time series regression).

- **Binary vs. Multiclass Classification:**
  - **Binary classification**: Two possible outcomes (e.g., churn prediction, fraud detection).
  - **Multiclass classification**: More than two categories (e.g., 8 defect types in image classification, 200 insurance claim outcomes).

- **Model Selection for Non-Linear Boundaries:**
  - Use **SVM with RBF kernel** for non-linear class boundaries (e.g., concentric or square/circular class separation).
  - **Decision Trees** can also handle non-linear boundaries, especially axis-aligned splits, but may overfit or underperform compared to SVM with RBF in complex boundaries.

- **Handling Imbalanced Datasets:**
  - Use **scale_pos_weight** in XGBoost to balance positive and negative classes:  
    ```python
    scale_pos_weight = num_negative / num_positive
    ```
  - Optimize for **AUC (Area Under the ROC Curve)** rather than accuracy or RMSE for imbalanced binary classification:
    ```python
    eval_metric = 'auc'
    ```
  - Consider **precision, recall, or F1-score** for evaluation, depending on business cost of false positives/negatives.

- **Model Evaluation Techniques:**
  - **ROC Curve**: Visualizes model performance across all classification thresholds; helps select optimal threshold for logistic regression.
  - **Confusion Matrix**: Analyze true/false positives/negatives to tune model for business needs (e.g., minimize false negatives in fraud detection).
  - **Precision**: Use when false positives are costly (e.g., medical diagnostics).
  - **Recall**: Use when false negatives are costly (e.g., fraud detection).
  - **F1 Score**: Use when both precision and recall are important.

- **Feature Engineering for Categorical Variables:**
  - **One-hot encoding**: Create binary columns for each category (e.g., wall color).
    ```python
    pd.get_dummies(df['Wall_Color'])
    ```
  - **Frequency encoding**: Replace category with its frequency in the training set.
  - **Avoid integer encoding for nominal categories** (e.g., Red=1, White=5), as it introduces false ordinal relationships.

- **Regularization to Prevent Overfitting:**
  - Use **L2 regularization**, **dropout**, or **early stopping** when validation accuracy lags behind training accuracy (e.g., 90% train vs. 80% validation).
  - In SageMaker, set regularization parameters in built-in algorithms or frameworks (e.g., `l2_regularization` in Linear Learner).

- **Forecasting vs. Classification:**
  - Use **forecasting/time series models** (e.g., Amazon Forecast, DeepAR) when predicting counts over time (e.g., number of claims per category per month).
  - Use **classification** when predicting the category of a single instance.

- **Image Classification at Scale:**
  - Use **Amazon SageMaker Image Classification** or **Amazon Rekognition Custom Labels** for large labeled image datasets.
  - Monitor for overfitting by comparing training and validation accuracy; apply regularization as needed.

- **AWS Service Selection:**
  - **Amazon SageMaker**: General-purpose ML platform for training, tuning, and deploying classification/regression models.
  - **Amazon Rekognition**: Managed service for image and video analysis (classification, object detection).
  - **Amazon Forecast**: Fully managed time series forecasting service for predicting future values (counts, demand).
  - **Amazon Comprehend**: For text classification and NLP tasks.

---

## Exam-Critical Points

- **Classification vs. Regression Decision Tree:**
  - If the target is a category (label), use classification.
  - If the target is a continuous number, use regression.
  - If the task is to forecast counts over time, use time series forecasting.

- **Common Misconceptions:**
  - **Linear regression** is not for classification tasks.
  - **Logistic regression** is for binary/multiclass classification, not regression.
  - **Random Cut Forest (RCF)** is for anomaly detection, not regression or classification.
  - **Principal Component Analysis (PCA)** is for dimensionality reduction, not prediction.

- **Imbalanced Data Gotchas:**
  - High accuracy can be misleading; always check confusion matrix.
  - Use **scale_pos_weight** in XGBoost for class imbalance.
  - Optimize for **AUC** or **precision/recall** as appropriate, not just accuracy.

- **Threshold Tuning:**
  - Use **ROC curve** to select the best classification threshold for logistic regression.
  - Changing the threshold affects the trade-off between precision and recall.

- **Feature Encoding Pitfalls:**
  - Never use arbitrary integer encoding for nominal categories (e.g., Red=1, White=5).
  - Use **one-hot encoding** or **frequency encoding** for categorical variables in regression/classification.

- **Overfitting vs. Underfitting:**
  - **Overfitting**: High train, low validation accuracy. Solution: regularization, more data, simpler model.
  - **Underfitting**: Low train and validation accuracy. Solution: more complex model, longer training, better features.

- **Metric Selection for Business Context:**
  - **Precision**: Use when false positives are costly (e.g., medical diagnosis).
  - **Recall**: Use when false negatives are costly (e.g., fraud detection).
  - **F1 Score**: Use when both are important.
  - **Accuracy**: Only reliable when classes are balanced.

- **Forecasting vs. Classification:**
  - Predicting the number of events per category per time period = **forecasting** (use Amazon Forecast).
  - Predicting the category of an individual event = **classification**.

- **SageMaker Algorithm Parameters:**
  - **XGBoost**:  
    - `scale_pos_weight`: Adjust for class imbalance.
    - `eval_metric`: Set to `'auc'` for imbalanced binary classification.
    - `max_depth`: Controls model complexity; tune to avoid over/underfitting.

- **Image Classification Best Practices:**
  - Use regularization (dropout, L2) if validation accuracy is much lower than training accuracy.
  - Human-level performance is a useful baseline for model evaluation.

- **AWS Service Mapping:**
  - **Classification/Regression**: Amazon SageMaker (XGBoost, Linear Learner, Image Classification).
  - **Forecasting**: Amazon Forecast.
  - **Image Classification**: Amazon Rekognition Custom Labels, SageMaker Image Classification.

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.