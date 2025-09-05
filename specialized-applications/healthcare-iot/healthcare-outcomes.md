# Healthcare Data and Patient Outcomes

## Core Knowledge and Implementation Details

- **Handling Data Anomalies & Missing Values (Patient Age Example)**
  - When a critical feature (e.g., age) contains erroneous values (e.g., age=0 for patients >65), do **not** drop the feature or large portions of data unless absolutely necessary.
  - **Impute missing/incorrect values** using the **mean or median** of the valid entries in the dataset.  
    ```python
    df.loc[df['age'] == 0, 'age'] = df[df['age'] > 0]['age'].median()
    ```
  - Median is often preferred over mean to reduce the impact of outliers.
  - Avoid using unsupervised clustering (e.g., k-means) for single-feature imputation; it's not designed for this purpose.

- **Logging & Debugging in SageMaker Studio**
  - **Amazon CloudWatch** is the primary AWS service for accessing logs and diagnosing errors in SageMaker Studio, including custom container/image failures.
  - CloudWatch automatically collects logs from SageMaker jobs, endpoints, and Studio applications.
  - **CloudTrail** tracks API calls for auditing, not application errors.
  - **Amazon S3** and **EBS** are for data storage, not for real-time log access.

- **Building Secure Medical Image Labeling Pipelines**
  - Use **Amazon SageMaker Ground Truth** for scalable, managed data labeling workflows.
  - For sensitive healthcare data, create a **private workforce** (not Mechanical Turk) to restrict access to authorized users only.
    - Configure private workforce via SageMaker console or API, using IAM or Cognito for user management.
  - Use the **built-in bounding box task type** for object localization in medical images (e.g., CT scans).
  - Prepare a **manifest file** listing S3 URIs for images and metadata.
  - Write clear, domain-specific labeling instructions for the workforce.

- **Encoding High-Cardinality, Noisy Categorical Features**
  - For text fields with many unique, potentially misspelled values (e.g., medication names), use **similarity encoding** in **SageMaker Data Wrangler**.
    - Similarity encoding creates vector embeddings that group similar strings (e.g., "Aspirin" and "Asprin") close together.
    - Avoid one-hot encoding for high-cardinality features; it leads to sparse, high-dimensional data.
    - Ordinal encoding is not suitable for non-ordinal categories.
    - Example Data Wrangler transformation:
      ```python
      # In Data Wrangler UI: Add 'Similarity Encoder' step for the column
      ```
  - Char-RNNs are not a standard AWS solution for spelling correction in tabular data.

- **SageMaker Ground Truth Labeling Job Steps**
  1. Create a **private workforce** (IAM/Cognito).
  2. Prepare a **manifest file** with S3 image paths.
  3. Choose the **bounding box** task type for area detection.
  4. Write detailed labeling instructions.
  5. Launch the labeling job via SageMaker console or API.

- **SageMaker Studio Custom Image Troubleshooting**
  - Access logs via **CloudWatch Logs** console.
  - Check for container startup errors, dependency issues, or misconfigured Dockerfiles.
  - Use CloudWatch metrics for resource utilization and error rates.

- **Data Wrangler Feature Encoding Options**
  - **Similarity Encoder:** For noisy, high-cardinality categorical data.
  - **One-Hot Encoder:** For low-cardinality, clean categorical data.
  - **Ordinal Encoder:** For ordinal categories only.
  - **Embeddings:** Useful for ML models that can leverage vector representations.

- **Security & Privacy in Healthcare ML Workflows**
  - Always use **private workforces** for PHI/PII data.
  - Restrict S3 bucket access via IAM policies.
  - Avoid Mechanical Turk for sensitive medical data.

- **Manifest File Format for Ground Truth**
  - JSON lines format, each line specifying the S3 URI and metadata.
    ```json
    {"source-ref": "s3://bucket/image1.png"}
    ```

- **Best Practices for Data Imputation**
  - Impute missing values using domain knowledge (e.g., age > 65).
  - Document imputation strategy for reproducibility.
  - Validate imputed values do not introduce bias.

## Exam-Critical Points

- **Key Differentiators**
  - **CloudWatch vs. CloudTrail:** CloudWatch for logs/metrics, CloudTrail for API auditing.
  - **Private Workforce vs. Mechanical Turk:** Use private workforce for privacy; Mechanical Turk is public and not suitable for sensitive data.
  - **Similarity Encoding vs. One-Hot/Ordinal:** Use similarity encoding for high-cardinality, noisy categorical features; one-hot for clean, low-cardinality; ordinal only for ordered categories.

- **Common Misconceptions & Gotchas**
  - **K-means clustering is NOT for missing value imputation**; it's for unsupervised clustering.
  - **Dropping critical features (e.g., age) or large data portions** can severely degrade model performance, especially with small datasets.
  - **Mechanical Turk exposes data to public workers**; never use for healthcare/PII.
  - **One-hot encoding is inefficient for high-cardinality features** (e.g., medication names with spelling errors).

- **Decision Trees for Exam Scenarios**
  - **Missing/Incorrect Feature Values:**
    - Is the feature critical? → Impute (mean/median).
    - Is the error widespread? → Impute, not drop.
    - Is there domain knowledge? → Use it for imputation.
  - **Labeling Sensitive Medical Images:**
    - Is privacy required? → Use private workforce.
    - Is the task object localization? → Use bounding box task.
  - **Encoding Categorical Features:**
    - High cardinality + noisy? → Similarity encoding.
    - Low cardinality + clean? → One-hot encoding.
    - Ordinal? → Ordinal encoding.

- **Must-Know AWS Service Details**
  - **CloudWatch:**  
    - Log groups for SageMaker jobs, endpoints, Studio apps.
    - Metrics for monitoring resource usage and errors.
  - **SageMaker Ground Truth:**  
    - Supports private, public, and vendor workforces.
    - Built-in task types: image classification, bounding box, semantic segmentation, etc.
  - **Data Wrangler:**  
    - GUI for feature engineering, including similarity encoding.
    - Integrates with SageMaker pipelines.

- **Technical Specifications**
  - **Similarity Encoder:**  
    - Maps strings to vectors; similar strings have similar vectors.
    - Reduces dimensionality vs. one-hot encoding.
  - **Manifest File:**  
    - Required for Ground Truth jobs; must reference S3 objects.

- **Implementation Patterns**
  - Always validate and clean data before model training.
  - Use managed AWS services for scalability, security, and compliance.
  - Document all preprocessing steps for auditability.

- **Exam Tip**
  - When in doubt, choose the option that preserves data integrity, ensures privacy, and leverages managed AWS services.

## References

- [SageMaker Ground Truth Private Workforce](https://docs.aws.amazon.com/sagemaker/latest/dg/sms-workforce-private.html)
- [Data Wrangler Similarity Encoder](https://docs.aws.amazon.com/sagemaker/latest/dg/data-wrangler-transform.html)
- [CloudWatch Logs for SageMaker](https://docs.aws.amazon.com/sagemaker/latest/dg/logging-cloudwatch.html)

## Quick Code Snippets

### Impute Age with Median
```python
df.loc[df['age'] == 0, 'age'] = df[df['age'] > 0]['age'].median()
```

### Similarity Encoding in Data Wrangler
- Add 'Similarity Encoder' step in UI for the target column

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.