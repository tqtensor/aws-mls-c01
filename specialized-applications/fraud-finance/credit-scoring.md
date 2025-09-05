# Credit Scoring and Loan Default Prediction

## Core Knowledge and Implementation Details

- **Dimensionality Reduction for Large Feature Sets**
  - Use **Principal Component Analysis (PCA)** or **autoencoders** to reduce thousands of raw attributes into a smaller set of uncorrelated features, preserving most information and speeding up training.
  - PCA is available in **Amazon SageMaker** via built-in algorithms (`sagemaker.amazon.pca`).
  - Example SageMaker PCA config:
    ```python
    from sagemaker import PCA
    pca = PCA(role=role,
              instance_count=1,
              instance_type='ml.m4.xlarge',
              num_components=50)
    ```
  - Autoencoders can be implemented using **TensorFlow** or **PyTorch** in SageMaker custom containers.

- **Hyperparameter Optimization (HPO) in SageMaker**
  - Use **SageMaker Automatic Model Tuning** for algorithms like **XGBoost**.
  - For fastest improvement, use **Warm Start HPO** to leverage previous tuning results:
    ```python
    tuner = HyperparameterTuner(
        estimator=xgb_estimator,
        objective_metric_name='validation:accuracy',
        hyperparameter_ranges=hyperparameter_ranges,
        strategy='Bayesian',
        warm_start_config=WarmStartConfig(
            type=WarmStartType.TransferLearning,
            parents=['previous-tuning-job-name']
        )
    )
    ```
  - Objective metric should match previous tuning job for continuity (e.g., `validation:accuracy`).

- **Model Explainability for Regulatory Compliance**
  - Use **Amazon SageMaker Clarify** to generate feature importance and SHAP value-based explanation reports for each prediction.
  - Clarify integrates with SageMaker endpoints and batch transform jobs.
  - Example Clarify config:
    ```python
    from sagemaker.clarify import ExplainerConfig
    explainer_config = ExplainerConfig(
        explainability_method='shap',
        baseline=[...],
        features=[...]
    )
    ```
  - Attach explanation reports to prediction outputs for audit and compliance.

- **Improving Model Accuracy**
  - Increase number of training passes (epochs) and perform more hyperparameter tuning.
  - Add new domain-specific features (e.g., credit history, transaction metadata).
  - Use more complex models if underfitting is detected (low accuracy on both train and test sets).

- **Feature Engineering Best Practices**
  - Avoid manual removal of highly correlated features when feature count is very large; prefer automated dimensionality reduction.
  - Normalization (scaling features to [0,1]) is necessary for some algorithms but does not address correlation or dimensionality issues.

- **Model Selection**
  - **XGBoost** is a popular choice for tabular credit scoring data; supports built-in SageMaker integration and HPO.
  - For explainability, tree-based models (like XGBoost) work well with Clarify.

- **Data Preparation**
  - Ensure training data is balanced for binary classification (e.g., default vs. non-default).
  - Use labeled datasets with sufficient size (e.g., 30,000 records).

- **SageMaker Service Integration**
  - Use **SageMaker Model Debugger** for training monitoring, but not for generating prediction explanations.
  - **AWS Lambda** and **CloudWatch** are not suitable for automated model explainability.

- **Incremental Training**
  - Not supported for SageMaker built-in XGBoost; retraining or warm start HPO is preferred for rapid improvement.

## Exam-Critical Points

- **PCA vs. Manual Feature Removal**
  - PCA/autoencoders reduce dimensionality and multicollinearity without manual inspection; manual removal is impractical for thousands of features.
  - PCA creates new uncorrelated features, retaining most variance/information.

- **Warm Start HPO vs. Starting from Scratch**
  - Warm Start HPO in SageMaker reuses previous tuning results, saving time and improving accuracy quickly.
  - Changing objective metrics (e.g., to AUC or F1) or doubling training jobs restarts tuning from scratch, which is slower.

- **Clarify vs. Debugger/Lambda/CloudWatch**
  - Only **SageMaker Clarify** provides automated, regulatory-grade model explanations with minimal development effort.
  - Debugger is for training issues, not explainability; Lambda/CloudWatch require custom code and are not designed for ML explainability.

- **Underfitting Solutions**
  - Low accuracy on both train and test sets indicates underfitting; solve by increasing model complexity, adding features, and more training passes.
  - Increasing regularization or reducing features/bins is for overfitting, not underfitting.

- **Hyperparameter Tuning Strategies**
  - Use **Bayesian optimization** for efficient search in SageMaker HPO.
  - Objective metric should be relevant to business goals (accuracy, AUC, F1).

- **Common Misconceptions**
  - Normalization does not solve feature correlation or dimensionality issues.
  - Incremental training is not universally supported; check algorithm documentation.
  - Removing correlated features manually is not scalable for large datasets.

- **Decision Tree for Model Improvement**
  - If accuracy is low and time is limited: Use Warm Start HPO.
  - If model is underfitting: Add features, increase passes, use complex models.
  - If model is overfitting: Increase regularization, reduce features.

- **Regulatory Reporting**
  - Always use Clarify for explainability in financial use cases.
  - Attach explanation reports to each prediction for audit trails.

- **Technical Specifications**
  - SageMaker built-in algorithms: XGBoost, PCA.
  - Clarify supports SHAP, feature importance, bias detection.
  - HPO supports Bayesian, random, grid search strategies.

- **Exam Patterns**
  - Look for keywords: "fastest", "least development effort", "explanation report", "highly correlated features", "low accuracy".
  - Match solution to scenario constraints (time, regulatory, feature count).

## References

- [SageMaker Automatic Model Tuning](https://docs.aws.amazon.com/sagemaker/latest/dg/automatic-model-tuning.html)
- [SageMaker Clarify](https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-feature-importance.html)
- [SageMaker PCA](https://docs.aws.amazon.com/sagemaker/latest/dg/pca.html)
- [SageMaker Built-in Algorithms](https://docs.aws.amazon.com/sagemaker/latest/dg/algos.html)
- [SageMaker Warm Start HPO](https://docs.aws.amazon.com/sagemaker/latest/dg/automatic-model-tuning-warm-start.html)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.