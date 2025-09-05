# Product and Content Recommendations

## Core Knowledge and Implementation Details

- **Amazon SageMaker Training with Large Datasets**
  - Use **Pipe input mode** to stream data directly from Amazon S3 to SageMaker training jobs, avoiding local storage limits and speeding up training.
  - **Implementation Steps**:
    1. Test training code locally on a small data subset in a SageMaker notebook.
    2. Launch a SageMaker training job referencing the full S3 dataset with Pipe input mode (`InputMode='Pipe'` in the `TrainingInput`).
    3. Example:  
       ```python
       from sagemaker.inputs import TrainingInput
       train_input = TrainingInput('s3://bucket/path', input_mode='Pipe')
       ```
  - **Best Practice**: Always validate code and parameters on a small sample before scaling to full data.

- **Amazon Personalize for Real-Time Recommendations**
  - Use the **event tracker** to ingest real-time user interactions (clicks, views, purchases) to keep recommendations relevant.
  - **Implementation Steps**:
    1. Create an event tracker in Personalize.
    2. Integrate your application to send events via the tracker endpoint.
    3. Reference: [Recording Events in Personalize](https://docs.aws.amazon.com/personalize/latest/dg/recording-events.html)
  - **Scenario**: If only historical data is available, recommendations may quickly become stale after a campaign; real-time events solve this.

- **Dataset Splitting for Recommendation Models**
  - For time-series or interaction data, **split the most recent 10% of interactions for each user** as the test set.
  - **Implementation Steps**:
    1. For each user, sort interactions by timestamp.
    2. Assign the last 10% to the test set, the rest to training.
    3. Avoid random splits or user-based splits unless specifically testing for cold-start scenarios.
  - **Code Example**:
    ```python
    def split_user_interactions(df, user_col, time_col, frac=0.1):
        test_idx = []
        for user, group in df.groupby(user_col):
            group = group.sort_values(time_col)
            n_test = int(len(group) * frac)
            test_idx.extend(group.index[-n_test:])
        test_set = df.loc[test_idx]
        train_set = df.drop(test_idx)
        return train_set, test_set
    ```

- **SageMaker Endpoint Scaling and Cost Optimization**
  - Use **Amazon Elastic Inference (EI)** to attach GPU acceleration to CPU instances for TensorFlow models, reducing cost and improving inference speed.
  - Configure **automatic scaling** for endpoints using the `InvocationsPerInstance` metric to handle variable traffic.
  - **Implementation Steps**:
    1. Attach EI accelerators in endpoint configuration.
    2. Set up autoscaling policies in SageMaker (via AWS Application Auto Scaling).
    3. Example scaling policy:
       ```json
       {
         "MetricName": "InvocationsPerInstance",
         "TargetValue": 50,
         "ScaleInCooldown": 300,
         "ScaleOutCooldown": 300
       }
       ```
  - **Scenario**: For predictable traffic spikes (e.g., monthly or daily), autoscaling ensures performance without over-provisioning.

- **Serverless Inference with Provisioned Concurrency**
  - Use **SageMaker Serverless Inference** for workloads with idle periods and predictable bursts.
  - **Provisioned Concurrency** ensures endpoints are warm during peak times, minimizing cold start latency.
  - **Implementation Steps**:
    1. Deploy model to a serverless endpoint.
    2. Configure provisioned concurrency for expected peak hours.
    3. Reference: [Serverless Endpoints](https://docs.aws.amazon.com/sagemaker/latest/dg/serverless-endpoints.html)
  - **Scenario**: Ideal for media/content recommendations with traffic spikes at specific times.

- **Choosing Inference Modes**
  - **Real-time inference**: For low-latency, interactive recommendations.
  - **Serverless inference**: For unpredictable or bursty traffic, with cost savings during idle periods.
  - **Asynchronous inference**: For large payloads or batch jobs (not suitable for <4MB, low-latency needs).
  - **Batch transform**: For offline, non-interactive recommendations.

- **Amazon Personalize Recipes**
  - Use **HRNN-Metadata** recipe when user/item metadata is available and relevant.
  - For real-time adaptation, prioritize event trackers over metadata enrichment.

- **Handling Cold Start Problems**
  - For new users with no interaction history, collect explicit preferences at signup and use metadata-driven models.
  - For evaluation, simulate cold start by holding out users from training (user-based split).

## Exam-Critical Points

- **Pipe Input Mode vs. File Input Mode in SageMaker**
  - **Pipe mode** streams data from S3, reducing disk usage and speeding up training start.
  - **File mode** downloads the entire dataset to local storage before training—problematic for large datasets.

- **Elastic Inference vs. GPU Instances**
  - **Elastic Inference** attaches GPU acceleration to CPU instances for supported frameworks (TensorFlow, MXNet), saving cost.
  - Not all ML frameworks/models are supported; check compatibility.

- **Serverless Inference vs. Real-Time Endpoints**
  - **Serverless**: Pay-per-request, scales to zero, best for bursty or unpredictable traffic.
  - **Provisioned concurrency**: Keeps endpoints warm for predictable traffic spikes.
  - **Real-time endpoints**: Always-on, higher baseline cost.

- **Dataset Splitting: User vs. Interaction-Based**
  - **Interaction-based split** (most recent per user): Evaluates model’s ability to predict future actions for known users.
  - **User-based split** (hold out users): Evaluates cold start/generalization to new users.
  - **Common Gotcha**: Mixing interactions from the same user in both train and test sets can cause data leakage.

- **Amazon Personalize Event Tracker**
  - **Event tracker** is required for ingesting real-time user interactions.
  - **Common Misconception**: Adding event type/value fields to historical data does not enable real-time adaptation.

- **Auto Scaling in SageMaker**
  - Use **InvocationsPerInstance** as the scaling metric for inference endpoints.
  - **Common Gotcha**: Burstable instances are not cost-effective for predictable, sustained traffic spikes.

- **Batch Transform vs. Asynchronous Inference**
  - **Batch transform**: For large, non-interactive jobs.
  - **Asynchronous inference**: For large payloads, but not suitable for low-latency, small (<4MB) requests.

- **Amazon Personalize Data Requirements**
  - **Historical data**: Used for initial training.
  - **Real-time events**: Needed for ongoing relevance and adaptation.

- **Model Deployment Patterns**
  - **Blue/green deployments**: Used for safe model updates, not for scaling inference capacity.

- **Technical Thresholds**
  - **Serverless inference payload limit**: <4 MB per request.
  - **Provisioned concurrency**: Set based on expected peak concurrent requests.

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.