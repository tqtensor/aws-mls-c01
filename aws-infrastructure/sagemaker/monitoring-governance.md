# Monitoring, Logging & Governance

## Core Knowledge & Implementation Details

- **Amazon SageMaker Model Monitor**
  - Use Model Monitor to detect data drift, data quality issues, and model quality degradation on deployed endpoints.
  - **Data Quality Baseline**: Create using representative training data; enables detection of changes in feature value distributions.
  - **emit_metrics Option**: Must be set to `Enabled` in the baseline constraints file to publish metrics to CloudWatch.
  - **Monitoring Jobs**: Schedule regular jobs to compare live inference data against the baseline; violations trigger CloudWatch metrics/alarms.
  - **Updating Baselines**: After retraining with new data, rerun the baseline job and update Model Monitor to use the new baseline for accurate drift detection.

- **Amazon CloudWatch**
  - Monitors operational metrics (CPU/GPU utilization, invocation errors, latency) for SageMaker endpoints.
  - Receives custom metrics (e.g., overfitting indicators) pushed from training scripts or SageMaker Debugger.
  - Set up **CloudWatch Alarms** to trigger notifications (via SNS) when thresholds are breached (e.g., data drift, overfitting).
  - Integrates with Model Monitor for automatic alerting on violations.

- **AWS CloudTrail**
  - Tracks all SageMaker API activity (e.g., notebook access, model deployment, endpoint invocation) for auditing and governance.
  - Logs are stored in Amazon S3 for review by auditors.
  - No code required for integration; enable CloudTrail for the account and configure S3 bucket destination.

- **Amazon SageMaker Feature Store**
  - Centralized repository for storing, managing, and auditing ML features and their metadata (e.g., sensitivity, authorship).
  - Supports creation of **feature groups** with metadata assignment per feature.
  - Metadata can be analyzed using Amazon QuickSight (for reporting) or SageMaker Studio (for development/analysis).
  - Least development effort: Use Feature Store + QuickSight for reporting; avoid custom data flows or DynamoDB unless required.

- **Amazon SNS (Simple Notification Service)**
  - Used with CloudWatch Alarms to send notifications (email, SMS, Lambda triggers) when monitoring thresholds are breached (e.g., overfitting detected).

- **SageMaker Debugger**
  - Monitors training jobs for issues like overfitting, non-convergence, or hardware bottlenecks.
  - Can define custom rules to capture specific training anomalies and push metrics to CloudWatch.

- **Data Drift Detection Workflow**
  - Enable Model Monitor data capture on endpoint.
  - Create baseline from training data.
  - Schedule monitoring jobs.
  - Set up CloudWatch alarms for drift metrics.
  - Retrain model and update baseline as needed.

- **Auditing & Governance**
  - Use CloudTrail for API call logging and compliance.
  - Use Feature Store for feature-level metadata management and sensitivity tagging.
  - Generate audit reports using QuickSight or SageMaker Studio.

- **Operational Monitoring**
  - Use CloudWatch for real-time resource utilization and error tracking.
  - Integrate with Model Monitor and Debugger for automated anomaly detection.

- **Global Model Deployment Considerations**
  - Monitor for data drift when expanding to new regions lacking historical data.
  - Use Model Monitor to alert when regional data deviates from baseline.
  - Retrain model with new regional data and update monitoring baselines.

## Exam-Critical Points

- **CloudWatch vs. CloudTrail**
  - *CloudWatch*: Monitors operational metrics, logs, and custom application metrics; used for alerting and resource monitoring.
  - *CloudTrail*: Tracks API calls and user actions for auditing; does NOT monitor resource utilization or errors.
  - *Exam Tip*: Use CloudTrail for "who did what" and CloudWatch for "what is happening".

- **Model Monitor Baseline Updates**
  - After retraining with new data, always rerun the baseline job and update Model Monitor to avoid false positives in drift detection.
  - *Gotcha*: Deploying a new model without updating the baseline will continue to trigger violations.

- **Feature Store Metadata**
  - Assign metadata (sensitivity, authorship) directly in Feature Store; avoid extra development with DynamoDB unless custom storage is required.
  - Use QuickSight for reporting with minimal setup; SageMaker Studio requires more development effort.

- **Overfitting Detection**
  - Push custom metrics (e.g., validation loss, accuracy) to CloudWatch from training scripts.
  - Set CloudWatch alarms and SNS notifications for automated alerting.
  - *Exam Tip*: Built-in algorithms may have automatic metric publishing; custom algorithms require explicit code to push metrics.

- **Data Drift vs. Model Quality Monitoring**
  - *Data Quality Baseline*: Monitors input feature distributions (data drift).
  - *Model Quality Baseline*: Monitors output predictions vs. ground truth (model performance).
  - *Exam Tip*: For feature distribution changes, use data quality baseline; for accuracy/F1 changes, use model quality baseline.

- **Least Development Effort Patterns**
  - Prefer managed services (Feature Store, Model Monitor, CloudTrail) over custom Lambda/data flows.
  - Use built-in integrations (QuickSight, CloudWatch, SNS) for reporting and alerting.

- **Common Misconceptions**
  - AWS Config tracks resource changes, not operational metrics or API activity.
  - Trusted Advisor provides recommendations, not monitoring or logging.
  - AWS Health monitors AWS service status, not application/model metrics.

- **Decision Trees for Monitoring & Governance**
  - Need to track API activity/audit? → Use CloudTrail.
  - Need to monitor resource utilization/errors? → Use CloudWatch.
  - Need to detect data drift/model degradation? → Use Model Monitor.
  - Need to manage/analyze feature metadata? → Use Feature Store + QuickSight.

- **Technical Parameters & Configurations**
  - `emit_metrics: Enabled` in Model Monitor baseline constraints for CloudWatch integration.
  - CloudTrail logs destination: S3 bucket.
  - CloudWatch alarm configuration: Set threshold on relevant metric (e.g., drift, overfitting).
  - Feature Store: Define feature groups and assign metadata fields.

- **Actionable Implementation Steps**
  - Enable CloudTrail and configure S3 for audit logs.
  - Set up Model Monitor with baseline and schedule jobs.
  - Push custom metrics to CloudWatch from training/inference code.
  - Configure CloudWatch alarms and SNS for notifications.
  - Use Feature Store for feature metadata; analyze with QuickSight for reporting.

---

**Use this cheatsheet to quickly identify the right AWS services, configurations, and workflows for monitoring, logging, and governance scenarios on the AWS Machine Learning Specialty exam.**

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.