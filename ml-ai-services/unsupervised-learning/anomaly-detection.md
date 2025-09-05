# Anomaly Detection & Outlier Analysis

## Core Knowledge & Implementation Details

- **AWS Services for Anomaly Detection:**
  - **Amazon SageMaker**: Use built-in algorithms like Random Cut Forest (RCF) for unsupervised anomaly detection; supports Batch Transform for offline inference and endpoints for real-time/asynchronous inference.
  - **Amazon Kinesis Data Analytics**: Provides built-in SQL extensions for RCF and kNN for real-time anomaly detection on streaming data.
  - **Amazon Kinesis Data Firehose**: Used for ingesting and delivering streaming data to destinations like Amazon S3 or as input for Kinesis Data Analytics.
  - **AWS Lambda**: Can be attached to Kinesis Data Streams for preprocessing or enrichment before anomaly scoring.
  - **Amazon S3**: Common storage for batch data, telemetry, and results.

- **Data Preprocessing & Missing Value Imputation:**
  - For critical features with erroneous or missing values (e.g., age=0 for patients >65), **replace with mean or median** of the feature to preserve data integrity and avoid bias.
  - Avoid dropping large portions of data or critical features unless absolutely necessary.
  - K-means clustering is **not** typically used for imputing missing values; use statistical imputation instead.

- **Streaming Anomaly Detection Pipeline:**
  - **Ingest data** with Kinesis Data Firehose.
  - **Process in real-time** using Kinesis Data Analytics with the RCF SQL extension for anomaly scoring.
  - **Store results** in Amazon S3 for downstream analysis or alerting.
  - Use **sliding windows** in Kinesis Data Analytics SQL for continuous adaptation to changing data patterns.

- **Batch vs. Real-Time Inference:**
  - **SageMaker Batch Transform**: Best for periodic, large-scale, offline inference jobs (e.g., hourly device telemetry files in S3).
  - **SageMaker Asynchronous Inference**: For large payloads and latency-insensitive workloads, but less cost-effective for regular, predictable batch jobs.
  - **SageMaker Processing**: Intended for data preprocessing, not for inference.
  - **SageMaker Endpoints**: For real-time or multi-container inference; not cost-effective for batch jobs.

- **Data Sampling for EDA in Data Wrangler:**
  - Use the **First K** option to import a manageable subset of data for exploratory data analysis (EDA), inferring K from domain knowledge to minimize compute usage.
  - Avoid importing the entire dataset unless necessary, as it consumes more resources.
  - Stratified or randomized sampling may be used if rare events must be represented, but First K is most resource-efficient for initial EDA.

- **Model Selection for Anomaly Detection:**
  - **Random Cut Forest (RCF)**: Unsupervised, adapts to changing patterns, suitable for streaming and batch data, available in SageMaker and Kinesis Data Analytics.
  - **k-Nearest Neighbors (kNN)**: Available as a SQL extension in Kinesis Data Analytics, but less common for anomaly detection compared to RCF.
  - **XGBoost**: Supervised, not suitable for unlabeled anomaly detection tasks.

- **Windowing in Streaming Analytics:**
  - Use **sliding windows** for continuous adaptation (RCF in Kinesis Data Analytics).
  - Use **tumbling windows** for periodic, non-overlapping analysis (kNN in Kinesis Data Analytics).

- **Integration Patterns:**
  - For real-time scoring: Kinesis Data Firehose → Kinesis Data Analytics (RCF) → S3.
  - For batch scoring: S3 (input) → SageMaker Batch Transform → S3 (output).

- **Cost Optimization:**
  - Batch Transform is more cost-effective for scheduled, batch inference jobs.
  - Asynchronous inference is cost-effective for unpredictable, large, or latency-insensitive requests.
  - Avoid persistent endpoints for infrequent or batch jobs.

- **Exploratory Data Analysis (EDA):**
  - Use Data Wrangler's sampling options to minimize compute.
  - Choose sampling strategy based on data distribution and anomaly frequency.

---

## Exam-Critical Points

- **Service Selection Decision Tree:**
  - **Streaming, real-time anomaly detection**: Use Kinesis Data Analytics with RCF SQL extension.
  - **Batch, offline anomaly detection**: Use SageMaker Batch Transform.
  - **Data preprocessing for EDA**: Use Data Wrangler with First K sampling.
  - **Missing value in critical feature**: Impute with mean/median, not clustering.

- **Key Differentiators:**
  - **RCF vs. kNN**: RCF is purpose-built for anomaly detection and adapts to changing data; kNN is less common for this use case.
  - **Batch Transform vs. Async Inference**: Batch Transform is for scheduled, large batch jobs; Async is for unpredictable, large, or slow requests.
  - **Kinesis Data Analytics vs. SageMaker**: Kinesis is for real-time streaming; SageMaker is for batch or endpoint inference.

- **Common Misconceptions & Gotchas:**
  - **K-means is not for missing value imputation**; use statistical methods instead.
  - **Dropping critical features or large data portions** can harm model performance, especially with small datasets.
  - **XGBoost is supervised**; do not use for unsupervised anomaly detection with unlabeled data.
  - **Kinesis Data Firehose is near real-time**, but sufficient for most streaming ingestion scenarios.
  - **SageMaker Processing is not for inference**; it's for data prep and transformation.

- **Must-Know Technical Details:**
  - **RCF in Kinesis Data Analytics**: Use SQL extension with sliding window for adaptive anomaly scoring.
  - **Batch Transform**: Reads from S3, processes in parallel, scales down after job completion.
  - **Data Wrangler Sampling**: First K is most resource-efficient; stratified/randomized may be needed for rare events.
  - **Imputation**: Use median over mean if outliers are present.
  - **Kinesis Data Analytics SQL**: Can use built-in RCF for anomaly detection without pre-training.
  - **Lambda with Kinesis**: Can preprocess/enrich data before scoring, but adds complexity and latency.

- **Patterns for Exam Scenarios:**
  - **Streaming + anomaly detection + real-time**: Kinesis Data Firehose → Kinesis Data Analytics (RCF) → S3.
  - **Batch files in S3 + periodic inference**: SageMaker Batch Transform.
  - **Missing/erroneous values in key features**: Impute with mean/median, not clustering or dropping.
  - **EDA with large S3 dataset**: Data Wrangler with First K sampling.

- **Thresholds & Parameters:**
  - **Batch Transform**: Suitable for jobs that can complete within a few minutes to hours.
  - **Async Inference**: For payloads up to 1GB, processing up to 15 minutes.
  - **RCF**: No need for labeled data; adapts to new patterns with sliding window.

- **Best Practices:**
  - Always preserve critical features (e.g., age in medical datasets) via imputation.
  - Use built-in AWS algorithms/services for managed, scalable, and cost-effective anomaly detection.
  - Choose sampling strategies in EDA that balance resource usage and data representativeness.

---

## References

- [Kinesis Data Analytics RCF SQL Extension](https://docs.aws.amazon.com/kinesisanalytics/latest/sqlref/sqlrf-random-cut-forest.html)
- [SageMaker Batch Transform vs. Async Inference](https://docs.aws.amazon.com/sagemaker/latest/dg/inference-cost-optimization.html)
- [Data Wrangler Sampling Options](https://aws.amazon.com/about-aws/whats-new/2022/04/amazon-sagemaker-data-wrangler-supports-random-sampling-stratified-sampling/)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.