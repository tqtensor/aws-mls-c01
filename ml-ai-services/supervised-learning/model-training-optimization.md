# Model Training & Optimization

## Core Knowledge & Implementation Details

- **Residual Plots for Regression Model Bias**  
  - Use residual plots to determine if a regression model is systematically overestimating or underestimating the target.  
  - Residual = Actual Value - Predicted Value; positive residuals indicate underestimation, negative indicate overestimation.  
  - AWS documentation: [Regression Model Insights](https://docs.aws.amazon.com/machine-learning/latest/dg/regression-model-insights.html).

- **Overfitting in Deep Learning Models**  
  - Overfitting is indicated by high training accuracy and low test accuracy (e.g., 99% train, 75% test).  
  - Increase dropout rate (especially at the flatten layer) to regularize and improve generalization.  
  - Dropout randomly disables neurons during training, forcing the model to learn redundant representations.

- **Regularization Techniques**  
  - **L1 Regularization (Lasso):**  
    - Shrinks less important feature weights to zero, effectively performing feature selection.  
    - Use for linear models when you need to reduce the number of features and prevent overfitting.
    - If all weights become zero, decrease the L1 regularization parameter.
  - **L2 Regularization (Ridge):**  
    - Penalizes large weights but does not set them to zero; use for smoothing but not feature elimination.
  - **Dropout:**  
    - Used in neural networks, not linear models.

- **Feature Engineering for Model Generalization**  
  - Use one-hot encoding for categorical variables (e.g., city, housing status) to avoid introducing ordinal relationships.
  - Standardize numerical features (e.g., account balances, interest rates) to ensure consistent scale, especially for regression models.
  - Reduce the number of feature combinations to decrease model complexity and mitigate overfitting.

- **XGBoost Hyperparameter Tuning**  
  - Lower `max_depth` to reduce tree complexity and prevent overfitting (e.g., from 30 to 6-7).
  - Increase `min_child_weight` to avoid creating branches for small sample sizes, further reducing overfitting.
  - `eta` (learning rate), `subsample`, and `gamma` also affect regularization and generalization.
  - For multiclass problems, use `objective='multi:softprob'` and set `num_class` appropriately.

- **Model Fit Diagnosis**  
  - Underfitting: Poor accuracy on both train and test sets.
    - Decrease regularization, increase training examples, and add more features.
  - Overfitting: High train accuracy, low test accuracy.
    - Increase regularization, increase dropout, and decrease feature combinations.

- **Data Preprocessing Best Practices**  
  - Standardize/normalize numerical features for regression and deep learning models.
  - One-hot encode categorical features for tree-based and linear models.
  - Apply regularization within the model, not directly to the dataset.

- **AWS Service-Specific Implementation**  
  - Use Amazon SageMaker for end-to-end model training, hyperparameter tuning, and deployment.
  - SageMaker supports built-in algorithms (XGBoost, Linear Learner, etc.) and custom TensorFlow/PyTorch models.
  - Configure hyperparameters via SageMaker’s `HyperparameterTuner` for automated optimization.

- **Low-Latency Prediction Requirements**  
  - For real-time predictions (e.g., ad bidding), use linear models with L1 regularization to reduce feature count and latency.
  - Deploy models using SageMaker endpoints for scalable, low-latency inference.

- **Handling Categorical and Numerical Data**  
  - Categorical: Prefer one-hot encoding over label encoding for non-ordinal categories.
  - Numerical: Standardize or normalize, especially when units differ (e.g., dollars vs. cents).

- **Common Model Training Steps**  
  - Data preprocessing: Clean, encode, and scale features.
  - Model selection: Choose based on problem type (regression/classification).
  - Hyperparameter tuning: Use grid/random search or SageMaker’s automated tuning.
  - Regularization: Apply L1/L2/dropout as appropriate.
  - Evaluation: Use residual plots, accuracy metrics, and cross-validation.

---

## Exam-Critical Points

- **Residual Plots vs. RMSE/AUC/Confusion Matrix**  
  - Residual plots diagnose bias in regression (over/underestimation); RMSE measures error magnitude only.
  - AUC and confusion matrix are for classification, not regression.

- **Dropout vs. Epochs/Learning Rate/Model Complexity**  
  - Increasing dropout combats overfitting; increasing epochs or model complexity worsens it.
  - Learning rate adjustments address optimization issues, not overfitting.

- **Regularization: L1 vs. L2 vs. Dropout**  
  - L1 eliminates features (weights to zero); L2 smooths weights but retains all features.
  - Dropout is only for neural networks, not linear models.

- **Feature Engineering Misconceptions**  
  - Increasing feature combinations increases complexity and risk of overfitting.
  - Decreasing feature combinations (feature selection) reduces overfitting.

- **XGBoost Overfitting Control**  
  - Lower `max_depth` and increase `min_child_weight` to reduce overfitting.
  - High `max_depth` (e.g., 30) is excessive and leads to memorization of training data.

- **Underfitting Solutions**  
  - Decrease regularization, increase training data, and add features.
  - Increasing regularization or reducing features will worsen underfitting.

- **Data Preprocessing Gotchas**  
  - Apply regularization in model training, not directly to data.
  - One-hot encoding is preferred for categorical variables; label encoding can introduce false ordinal relationships.

- **AWS Service Decision Criteria**  
  - Use SageMaker for scalable training, hyperparameter tuning, and deployment.
  - Choose built-in algorithms for standard tasks; use custom frameworks for advanced models.

- **Exam Scenario Patterns**  
  - Overfitting: High train, low test accuracy → increase regularization, dropout, reduce features.
  - Underfitting: Low train and test accuracy → decrease regularization, add features, increase data.

- **Technical Specifications & Thresholds**  
  - XGBoost: Typical `max_depth` is 6-7; higher values increase risk of overfitting.
  - Dropout rates: Commonly 0.2–0.5; higher rates for severe overfitting.
  - L1 regularization: If all weights are zero, reduce the regularization parameter.

- **Common Misconceptions**  
  - Dropout is not applicable to linear models.
  - Increasing epochs or model complexity does not solve overfitting.
  - Regularization is not applied directly to data, but to model loss functions.

- **Code Example: SageMaker Hyperparameter Tuning (Python)**
  ```python
  from sagemaker.tuner import HyperparameterTuner, IntegerParameter, ContinuousParameter

  tuner = HyperparameterTuner(
      estimator=xgboost_estimator,
      objective_metric_name='validation:accuracy',
      hyperparameter_ranges={
          'max_depth': IntegerParameter(3, 10),
          'min_child_weight': IntegerParameter(1, 6),
          'eta': ContinuousParameter(0.01, 0.3)
      },
      max_jobs=20,
      max_parallel_jobs=3
  )
  tuner.fit({'train': train_data, 'validation': val_data})
  ```

## References

- [Model Fit: Underfitting vs. Overfitting](https://docs.aws.amazon.com/machine-learning/latest/dg/model-fit-underfitting-vs-overfitting.html)
- [SageMaker Built-in Algorithms](https://docs.aws.amazon.com/sagemaker/latest/dg/algos.html)
- [XGBoost Hyperparameters](https://docs.aws.amazon.com/sagemaker/latest/dg/xgboost.html)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.