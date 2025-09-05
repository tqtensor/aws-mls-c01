# Model Evaluation & Metrics

## Core Knowledge & Implementation Details

- **Classification Model Comparison:**  
  - Use **Area Under the ROC Curve (AUC)** to compare classification models.  
  - AUC is threshold-invariant and measures the model's ability to distinguish between classes.
  - For binary and multiclass problems, AUC can be generalized (One-vs-Rest strategy in scikit-learn).
  - AWS documentation: [Cross-validation and AUC](https://docs.aws.amazon.com/machine-learning/latest/dg/cross-validation.html).

- **Confusion Matrix Interpretation:**  
  - **True class frequency**: Percentage of actual samples for a class in the evaluation set.
  - **Predicted class frequency**: Percentage of predictions assigned to a class.
  - Example: For Romance, true class frequency = 57.92%; for Adventure, predicted class frequency = 13.12%.
  - AWS reference: [Multiclass Model Insights](https://docs.aws.amazon.com/machine-learning/latest/dg/multiclass-model-insights.html).

- **Cross-Validation for Imbalanced Data:**  
  - Use **Stratified k-Fold Cross-Validation** (e.g., k=5) to maintain class distribution in each fold.
  - Essential for datasets with rare events (e.g., disease prevalence 3%).
  - AWS SageMaker supports stratified splits in built-in algorithms.

- **Improving Regression Models (Residual Analysis):**  
  - If residuals show non-linearity, consider:
    - **Creating separate models for different data sections** (piecewise regression).
    - **Applying non-linear data transformations** (log, sqrt, Box-Cox).
    - **Switching to non-linear models** (e.g., tree-based, polynomial regression).
  - Avoid downsampling or arbitrary offsets unless justified by data distribution.

- **Hyperparameter Tuning with AWS SageMaker:**  
  - Use **Amazon SageMaker Automatic Model Tuning (AMT)** for hyperparameter optimization.
  - Specify ranges for parameters (e.g., eta, alpha, min_child_weight, max_depth for XGBoost).
  - AMT automates training jobs, tracks metrics (AUC), and selects best configuration.
  - Example config:
    ```python
    from sagemaker.tuner import HyperparameterTuner, IntegerParameter, ContinuousParameter
    tuner = HyperparameterTuner(
        estimator=xgb_estimator,
        objective_metric_name='validation:auc',
        hyperparameter_ranges={
            'eta': ContinuousParameter(0.01, 0.3),
            'alpha': ContinuousParameter(0, 10),
            'min_child_weight': IntegerParameter(1, 10),
            'max_depth': IntegerParameter(3, 10)
        },
        max_jobs=20,
        max_parallel_jobs=3
    )
    ```

- **Metric Selection for Sensitive Binary Classification:**  
  - When **false positives are costly**, optimize for **Precision**.
  - Precision = TP / (TP + FP); minimizes false positives.
  - Use threshold tuning to maximize precision in AWS SageMaker model evaluation.

- **Regression Model Evaluation Metrics:**  
  - Use **Mean Squared Error (MSE)** and **Root Mean Squared Error (RMSE)** for regression tasks.
  - MSE: Average squared difference between predicted and actual values.
  - RMSE: Square root of MSE; interpretable in original units.
  - Example (SageMaker built-in metrics):
    ```python
    from sklearn.metrics import mean_squared_error
    mse = mean_squared_error(y_true, y_pred)
    rmse = mse ** 0.5
    ```

- **AWS Service Selection for Model Training & Evaluation:**  
  - Use **Amazon SageMaker** for managed training, evaluation, and hyperparameter tuning.
  - Avoid manual EMR cluster setup for standard ML tasks; SageMaker reduces operational overhead.
  - SageMaker provides built-in algorithms (XGBoost, Linear Learner) and supports custom Docker images.

- **Best Practices for Model Evaluation:**  
  - Always match metric to problem type:  
    - Classification: AUC, Precision, Recall, F1  
    - Regression: MSE, RMSE, MAE, MAPE
  - For imbalanced data, use stratified sampling and metrics robust to class imbalance (AUC, Precision-Recall curves).

- **AWS Model Insights & Monitoring:**  
  - Use SageMaker Model Monitor to track metrics (accuracy, precision, recall, AUC, MSE, RMSE) post-deployment.
  - Configure monitoring schedules and alerts for metric drift.

---

## Exam-Critical Points

- **AUC vs. Other Metrics:**  
  - AUC is preferred for comparing classification models, especially with imbalanced classes.
  - Recall alone is insufficient; AUC considers both TPR and FPR across thresholds.
  - MAPE is for regression, not classification.

- **Confusion Matrix Frequencies:**  
  - True class frequency = actual class proportion in dataset.
  - Predicted class frequency = proportion of predictions for a class.
  - Don't confuse row/column totals in confusion matrix.

- **Stratified vs. Regular k-Fold:**  
  - Stratified k-Fold preserves class distribution; regular k-Fold may result in folds with no positive samples in imbalanced datasets.
  - Always use stratified for rare event classification.

- **Residual Plot Interpretation:**  
  - Non-random residual patterns indicate model misspecification (non-linearity, heteroscedasticity).
  - Downsampling does not fix model bias; use model or data transformation.

- **SageMaker AMT vs. Manual Tuning:**  
  - AMT automates hyperparameter search, reducing manual effort and error.
  - Manual EMR setup is operationally heavy and not recommended for standard tuning tasks.

- **Precision vs. Recall Decision:**  
  - Optimize **Precision** when false positives are costly.
  - Optimize **Recall** when false negatives are costly.
  - F1 is a balance; not optimal when one error type dominates.

- **Regression Metric Selection:**  
  - Use MSE/RMSE for continuous prediction tasks.
  - Accuracy/Precision are not applicable to regression.

- **AWS Service Differentiators:**  
  - SageMaker: Managed ML, built-in tuning, monitoring, scalable.
  - EMR: Custom big data processing, more manual setup.
  - AWS Marketplace: For third-party algorithms, not standard for hyperparameter tuning.

- **Common Gotchas:**  
  - Don't use classification metrics for regression problems.
  - Don't use accuracy/misclassification rate for imbalanced classification.
  - Always check if metric matches business cost scenario (e.g., FP vs. FN).

- **Implementation Patterns:**  
  - For hyperparameter tuning:  
    - Use SageMaker AMT, specify metric (e.g., 'validation:auc'), set parameter ranges.
  - For evaluation:  
    - Use SageMaker built-in metrics or scikit-learn for MSE/RMSE/AUC.
  - For cross-validation:  
    - Use stratified k-Fold for imbalanced data, supported in scikit-learn and SageMaker.

---

## References

- [SageMaker Automatic Model Tuning](https://docs.aws.amazon.com/sagemaker/latest/dg/automatic-model-tuning.html)  
- [Multiclass Model Insights](https://docs.aws.amazon.com/machine-learning/latest/dg/multiclass-model-insights.html)  
- [SageMaker Model Monitor](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html)  
- [Cross-validation strategies](https://towardsdatascience.com/understanding-8-types-of-cross-validation-80c935a4976d)  
- [Piecewise Linear Regression](https://towardsdatascience.com/piecewise-linear-regression-model-what-is-it-and-when-can-we-use-it-93286cfee452)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.