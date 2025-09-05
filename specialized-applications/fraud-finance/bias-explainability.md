# Bias and Explainability in Finance

## Core Knowledge and Implementation Details

- **Amazon SageMaker Clarify for Explainability & Bias Detection**
  - Use SageMaker Clarify to analyze both pre-training and post-training bias, and to generate explainability reports for ML models.
  - Clarify supports SHAP (SHapley Additive Explanations) for feature attribution, allowing you to explain individual predictions and overall model behavior.
  - To run an explainability job, configure Clarify with your model endpoint, baseline dataset (usually training data), and specify SHAP analysis in the job config.
  - Example: For XGBoost models deployed on SageMaker, set up a Clarify job to compute SHAP values for each prediction, enabling per-customer explanations for credit decisions.

- **SageMaker Model Hosting & Explainability Integration**
  - Deploy trained models (e.g., XGBoost) using SageMaker model hosting services for scalable, managed inference.
  - Clarify jobs can be run against deployed endpoints without retraining, making it operationally efficient for post-hoc explainability.

- **SageMaker Debugger for Model Analysis**
  - SageMaker Debugger can be configured during training to collect and calculate SHAP values, but this requires retraining the model.
  - Debugger is more suitable for deep-dive model introspection and debugging during development, not for operational explainability of already deployed models.

- **Feature Importance Visualization**
  - XGBoost’s `plot_importance()` method provides global feature importance, but does not explain individual predictions.
  - For regulatory or customer-facing scenarios, use SHAP values for local (per-prediction) explanations.

- **Pretraining Bias Metrics in SageMaker Clarify**
  - For bias in distributions (e.g., loan amounts across demographic groups), use statistical distance metrics:
    - **Jensen-Shannon divergence**
    - **Kullback-Leibler divergence**
    - **Total variation distance**
  - These metrics compare probability distributions between groups and are configured in Clarify’s bias analysis job.

- **Class Imbalance Detection**
  - Class imbalance (CI) is detected when certain classes (e.g., age groups) are underrepresented in the dataset.
  - Clarify automatically computes CI as part of pretraining bias analysis; monitor CI to avoid models that underperform for minority groups.

- **Data Preparation for Bias & Explainability**
  - Split data into training, validation, and test sets before running bias analysis.
  - Use categorical variables (e.g., region, loan type, age group) as facets for bias analysis in Clarify.

- **Operational Efficiency in Explainability**
  - For deployed models, prefer Clarify explainability jobs over retraining with Debugger for faster, scalable, and non-intrusive explanations.
  - Clarify integrates with SageMaker Experiments and can output results to S3 for further analysis and visualization.

- **Model Monitoring vs. Explainability**
  - SageMaker Model Monitor tracks data drift and model quality, but does not natively generate SHAP values for explainability.
  - Use Model Monitor for ongoing production monitoring; use Clarify for explainability and bias analysis.

- **Common Use Cases**
  - Credit approval/denial explanations for customers (regulatory compliance, transparency).
  - Loan risk modeling with bias checks across demographic variables.
  - Detecting and mitigating class imbalance in financial datasets.

## Exam-Critical Points

- **Clarify vs. Debugger for Explainability**
  - **Clarify:** Best for post-hoc explainability of deployed models; does not require retraining; supports SHAP for individual predictions.
  - **Debugger:** Requires retraining; collects SHAP during training; less operationally efficient for already deployed models.

- **Bias Metrics Selection**
  - For distributional bias (loan amounts across groups): Use Jensen-Shannon divergence, Kullback-Leibler divergence, and Total variation distance.
  - For class imbalance (underrepresented groups): Use Class Imbalance (CI) metric.

- **Feature Importance vs. Explainability**
  - `plot_importance()` (XGBoost): Only global feature importance, not per-prediction explanations.
  - SHAP (via Clarify): Local explanations for each prediction; required for regulatory and customer-facing scenarios.

- **Model Monitor Misconception**
  - Model Monitor does not generate SHAP values; it is for monitoring drift and data quality, not explainability.

- **Clarify Configuration Essentials**
  - Specify baseline dataset, model endpoint, and SHAP analysis in Clarify job config.
  - Output results to S3 for visualization and reporting.

- **Common Gotchas**
  - Do not retrain models just to get SHAP values if explainability is needed for deployed models—use Clarify.
  - Class imbalance refers to underrepresentation in input features (e.g., age group), not output labels.

- **Decision Tree for Explainability in Finance**
  - Need to explain deployed model predictions? → Use SageMaker Clarify SHAP job.
  - Need to debug or analyze during training? → Use SageMaker Debugger.
  - Need to monitor production data drift? → Use SageMaker Model Monitor.

- **Technical Details for Exam**
  - SHAP values quantify feature impact for each prediction; required for explainability in regulated industries.
  - Bias metrics in Clarify are configured per facet (categorical variable) and can be run pre- or post-training.
  - Always split data before bias analysis; bias metrics are sensitive to data partitioning.

- **Regulatory & Transparency Requirements**
  - Financial institutions must provide clear, per-customer explanations for credit decisions; SHAP via Clarify is the AWS-recommended approach.

## References

- [SageMaker Clarify Documentation](https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-measure-data-bias.html)
- [SageMaker Debugger Documentation](https://docs.aws.amazon.com/sagemaker/latest/dg/debugger.html)
- [Model Monitor Documentation](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html)
- [SHAP Documentation](https://shap.readthedocs.io/en/latest/)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.