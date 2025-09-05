# Fraud and Anomaly Detection Models

## Core Knowledge and Implementation Details

- **AWS Services for Fraud Detection**
  - **Amazon SageMaker**: Primary service for building, training, and deploying ML models (e.g., XGBoost, SVM, Decision Trees).
  - **SageMaker JumpStart**: Provides pre-built solutions and models for rapid prototyping, including fraud detection templates.
  - **SageMaker Clarify**: Used for bias detection and explainability in ML models; integrates directly with SageMaker Studio.
  - **Amazon S3**: Storage for raw and processed transactional data.
  - **Amazon SageMaker Studio**: Unified IDE for data processing, model development, and evaluation.
  - **SMOTE (Synthetic Minority Oversampling Technique)**: Can be implemented within SageMaker Studio or via built-in libraries to balance imbalanced datasets.
  - **Amazon EMR**: Can be used for large-scale data processing, but introduces more operational overhead compared to SageMaker Studio.
  - **Amazon Augmented AI (A2I)**: Used for human review workflows, not for bias detection.

- **Model Selection for Binary Classification**
  - **Support Vector Machine (SVM) with Non-Linear Kernel (e.g., RBF)**: Best for non-linear, low-dimensional feature spaces (e.g., age of account & transaction month); excels at separating classes with complex boundaries.
  - **Decision Tree**: Effective for maximizing recall, especially for the minority (fraudulent) class; handles non-linear boundaries and imbalanced data well.
  - **Logistic Regression & Perceptron**: Suitable for linearly separable data; less effective for complex, non-linear boundaries.
  - **XGBoost**: Gradient boosting algorithm, robust for tabular data and imbalanced classification tasks.

- **Handling Imbalanced Data**
  - **SMOTE on Minority Class**: Oversample fraudulent transactions to balance class distribution before training; improves recall and model robustness.
    ```python
    from imblearn.over_sampling import SMOTE
    smote = SMOTE()
    X_resampled, y_resampled = smote.fit_resample(X_train, y_train)
    ```
  - **Do NOT Oversample Majority Class or Undersample Minority Class**: These approaches worsen imbalance or lose critical fraud data.

- **Model Evaluation Metrics**
  - **True Positive Rate (TPR) / Recall**: Fraction of actual frauds correctly identified; critical for fraud detection.
  - **Area Under Precision-Recall Curve (AUPRC)**: Best for imbalanced datasets; summarizes trade-off between precision and recall.
  - **F1 Score**: Harmonic mean of precision and recall; useful when both metrics are important.
  - **Accuracy**: Not reliable for imbalanced data (e.g., 98% non-fraud); can be misleading.
  - **Specificity & False Positive Rate**: Focus on negative class; less relevant when goal is to maximize fraud detection.

- **Implementation Steps for AWS Fraud Detection Pipeline**
  1. **Data Ingestion**: Store raw transactional data in Amazon S3.
  2. **Data Preprocessing**: Clean missing values, encode categorical features, and balance classes using SMOTE in SageMaker Studio.
  3. **Model Development**: Use SageMaker JumpStart for rapid prototyping; select appropriate algorithm (SVM-RBF, Decision Tree, XGBoost).
  4. **Bias Detection**: Run SageMaker Clarify to check for bias before finalizing the model.
  5. **Model Training & Evaluation**: Train on balanced data, evaluate using TPR, AUPRC, and F1 Score.
  6. **Deployment**: Deploy model endpoint via SageMaker for real-time fraud detection.

- **Technical Specifications & Parameters**
  - **SVM Kernel Choice**: Use RBF or polynomial kernel for non-linear boundaries.
    ```python
    from sklearn.svm import SVC
    model = SVC(kernel='rbf')
    ```
  - **Decision Tree Depth**: Tune max_depth to avoid overfitting; shallow trees for interpretability, deeper for complex boundaries.
  - **XGBoost Parameters**: Use `scale_pos_weight` to handle class imbalance.
    ```python
    import xgboost as xgb
    model = xgb.XGBClassifier(scale_pos_weight=ratio)
    ```
  - **Clarify Bias Metrics**: Use pre-built bias reports in SageMaker Clarify for feature and label bias.

- **Common Use Cases & Scenarios**
  - **Credit Card Fraud Detection**: Highly imbalanced (2% fraud); prioritize recall and AUPRC.
  - **Real-Time Transaction Scoring**: Deploy model as SageMaker endpoint; ingest new transactions from S3 or streaming source.

## Exam-Critical Points

- **Key Differentiators**
  - **SVM with Non-Linear Kernel vs. Decision Tree**: SVM-RBF is optimal for non-linear, circular/elliptical boundaries; Decision Tree excels at maximizing recall and handling rectangular boundaries.
  - **SageMaker Clarify vs. Model Monitor**: Clarify is for pre-deployment bias detection; Model Monitor is for post-deployment drift and bias monitoring.
  - **SMOTE Usage**: Always apply to minority class (fraud) before training; never to majority class.

- **Common Misconceptions & Gotchas**
  - **Accuracy on Imbalanced Data**: High accuracy does NOT mean good fraud detection; always check recall and AUPRC.
  - **Specificity & False Positive Rate**: These metrics focus on the negative class; not suitable when the goal is to maximize fraud detection.
  - **Amazon A2I**: Not designed for bias detection; used for human-in-the-loop review.
  - **Undersampling Minority Class**: Reduces ability to detect fraud; always avoid.

- **Decision Patterns for Exam Scenarios**
  - **If the goal is to maximize detection of fraud (minority class):**
    - Use recall (TPR), AUPRC, and/or F1 score as optimization metrics.
    - Apply SMOTE to minority class before training.
    - Prefer Decision Tree or SVM with non-linear kernel for non-linear boundaries.
  - **If operational overhead is a concern:**
    - Use SageMaker Studio + JumpStart + Clarify for an integrated, low-overhead workflow.
    - Avoid EMR and A2I unless specifically required.

- **Must-Know Facts & Technical Details**
  - **Recall = Sensitivity = True Positive Rate (TPR)**
  - **Precision-Recall Curve**: More informative than ROC curve for imbalanced datasets.
  - **F1 Score**: Useful when both precision and recall are important; especially in fraud detection.
  - **SMOTE**: Synthetic Minority Oversampling Technique; generates synthetic samples for minority class.
  - **SageMaker Clarify**: Generates bias reports for both features and labels; integrates with SageMaker Studio.
  - **XGBoost**: Use `scale_pos_weight` to address class imbalance.
  - **Decision Tree**: Can be tuned for higher recall by adjusting split criteria and pruning.
  - **SVM-RBF**: Maps data to higher-dimensional space for non-linear separation; optimal for complex boundaries.
  - **Model Deployment**: Use SageMaker endpoints for real-time scoring; monitor with Model Monitor post-deployment.

## Quick Reference Code Snippets

```python
# SMOTE in SageMaker Studio
from imblearn.over_sampling import SMOTE
smote = SMOTE()
X_resampled, y_resampled = smote.fit_resample(X_train, y_train)

# SVM with RBF Kernel
from sklearn.svm import SVC
model = SVC(kernel='rbf')
model.fit(X_resampled, y_resampled)

# XGBoost with Imbalanced Data
import xgboost as xgb
model = xgb.XGBClassifier(scale_pos_weight=ratio)
model.fit(X_resampled, y_resampled)
```

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.