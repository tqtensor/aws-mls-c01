# Model Deployment & Endpoint Operations

## Core Knowledge & Implementation Details

- **Amazon SageMaker Endpoints for Real-Time Inference**
  - Deploy trained models as real-time endpoints using SageMaker.
  - Endpoints can host one or more models (production variants) for A/B testing or gradual rollouts.
  - Use `InvokeEndpoint` API for real-time predictions.

- **Monitoring Endpoint Performance with Amazon CloudWatch**
  - SageMaker automatically publishes key metrics (latency, CPU, memory utilization) to CloudWatch.
  - Create CloudWatch dashboards for a unified view of endpoint performance during load testing.
  - Use CloudWatch alarms to trigger Auto Scaling based on utilization metrics.
  - Memory utilization metrics may require the CloudWatch agent, which is pre-installed on SageMaker instances.

- **Deploying Locally Trained Models to SageMaker**
  - Serialize (pickle, joblib, etc.) your locally trained model.
  - Build a Docker image with inference code (serving logic).
  - Tag the image with the Amazon ECR registry hostname.
  - Push the Docker image to Amazon Elastic Container Registry (ECR).
  - SageMaker only supports images hosted in ECR for custom containers.

- **A/B Testing and Traffic Splitting with Production Variants**
  - Use a single SageMaker endpoint with multiple production variants (models/versions).
  - Control traffic distribution via the `InitialVariantWeight` (on creation) or `DesiredWeight` (for updates).
  - Use the `UpdateEndpointWeightsAndCapacities` API to adjust traffic weights without downtime.
  - For targeted testing (e.g., preview users), specify the `TargetVariant` parameter in `InvokeEndpoint` calls.

- **Multi-Model Endpoints for Cost Optimization**
  - Use SageMaker Multi-Model Endpoints to host many models on a single endpoint.
  - Models are loaded from S3 on demand, reducing idle resource usage.
  - Use the open-source Multi-Model Server (MMS) container or SageMaker’s built-in multi-model support.
  - Specify the `TargetModel` parameter in `InvokeEndpoint` to select the model at runtime.

- **Batch Transform for Offline Inference**
  - Use SageMaker Batch Transform for large-scale, asynchronous inference jobs.
  - Not suitable for real-time or per-request inference scenarios.

- **Endpoint Update and Model Versioning**
  - Use `UpdateEndpoint` to swap models or add new variants without downtime.
  - Use `CreateEndpointConfig` to define new configurations (models, weights, instance types).
  - Gradually shift traffic to new models by incrementally increasing their variant weight.

- **Integration with Application Layer**
  - For minimal application changes, use a single endpoint and manage traffic via SageMaker configuration.
  - Avoid using external load balancers (ALB/NLB) or DNS (Route 53) for model versioning unless required.

- **Key API Operations**
  - `CreateEndpointConfig`: Define endpoint configuration, models, and traffic weights.
  - `UpdateEndpoint`: Apply new configuration to an existing endpoint.
  - `UpdateEndpointWeightsAndCapacities`: Adjust traffic weights for production variants.
  - `InvokeEndpoint`: Call the endpoint for inference, optionally specifying `TargetVariant` or `TargetModel`.

- **Best Practices**
  - Use production variants for A/B testing, canary deployments, and gradual rollouts.
  - Use multi-model endpoints for scenarios with many models and low per-model traffic.
  - Monitor all endpoints with CloudWatch for performance and scaling.

## Exam-Critical Points

- **Production Variants vs. Multiple Endpoints**
  - Use production variants on a single endpoint for A/B testing and traffic splitting.
  - Multiple endpoints increase operational overhead and complicate traffic management.

- **Multi-Model Endpoints vs. Multiple Endpoints**
  - Multi-model endpoints are ideal for hosting many models with low, sporadic traffic.
  - Reduces cost and management overhead compared to one endpoint per model.

- **CloudWatch Monitoring**
  - SageMaker natively integrates with CloudWatch for latency, CPU, and (with agent) memory metrics.
  - Avoid using Athena, QuickSight, Elasticsearch, or Kibana for real-time endpoint monitoring.

- **Model Deployment from Local Training**
  - SageMaker requires Docker images to be in ECR, not Docker Hub or S3.
  - Always build and tag your image for ECR before pushing.

- **Traffic Management Parameters**
  - `InitialVariantWeight`: Set at endpoint config creation for each production variant.
  - `DesiredWeight`: Used with `UpdateEndpointWeightsAndCapacities` for live traffic shifting.
  - `TargetVariant`: Used in `InvokeEndpoint` to direct specific requests to a variant (e.g., for preview users).
  - `TargetModel`: Used in multi-model endpoints to select the model at runtime.

- **Batch Transform Limitations**
  - Not suitable for real-time inference or scenarios requiring per-request model selection.

- **Operational Overhead Considerations**
  - Prefer SageMaker-native features (production variants, multi-model endpoints) over external solutions (ALB, NLB, Route 53) for model versioning and traffic control.
  - Avoid managing multiple EC2 instances for model hosting when SageMaker endpoints or multi-model endpoints suffice.

- **Common Misconceptions**
  - CloudWatch does not log memory utilization by default, but SageMaker instances have the agent pre-installed.
  - You cannot use Docker Hub or S3 as a registry for SageMaker custom containers—only ECR is supported.
  - Batch transform does not provide real-time inference or traffic splitting.

- **Decision Tree for Model Deployment**
  - **Single model, real-time:** Use standard SageMaker endpoint.
  - **Multiple models, A/B testing:** Use production variants on a single endpoint.
  - **Many models, low traffic per model:** Use multi-model endpoint.
  - **Offline/batch inference:** Use batch transform.

- **Must-Know API References**
  - [SageMaker Monitoring with CloudWatch](https://docs.aws.amazon.com/sagemaker/latest/dg/monitoring-cloudwatch.html)
  - [SageMaker Multi-Model Endpoints](https://docs.aws.amazon.com/sagemaker/latest/dg/multi-model-endpoints.html)
  - [A/B Testing with Production Variants](https://docs.aws.amazon.com/sagemaker/latest/dg/model-ab-testing.html)
  - [Custom Containers in SageMaker](https://sagemaker-workshop.com/custom/containers.html)

- **Technical Specifications**
  - SageMaker endpoints support auto scaling based on CloudWatch metrics.
  - Model artifacts for multi-model endpoints must be stored in S3.
  - Production variants can be updated live without downtime.

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.
