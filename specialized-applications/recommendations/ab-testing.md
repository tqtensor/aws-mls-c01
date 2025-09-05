# A/B and Canary Testing Strategies

## Core Knowledge and Implementation Details

- **Amazon SageMaker Endpoints & Production Variants**
  - SageMaker endpoints can host multiple model versions simultaneously using **production variants** within a single endpoint configuration.
  - Each production variant specifies a model, compute resources, and a **variant weight** (traffic percentage).
  - Example: To split traffic 70/15/15 between three models, set `VariantWeight` for each production variant accordingly in the endpoint config.

- **Traffic Routing & Control**
  - **Variant weights** control the percentage of inference requests routed to each model.
  - You can **dynamically update traffic distribution** using the `UpdateEndpointWeightsAndCapacities` API without downtime.
  - For user-specific routing (e.g., all European users to a specific model), use the `TargetVariant` parameter in the `InvokeEndpoint` API call to override default routing.

- **A/B Testing Implementation Steps**
  1. **Create a new endpoint configuration** with multiple production variants (one per model/version).
  2. **Update the existing endpoint** to use the new configuration (`UpdateEndpoint` API).
  3. **Set initial traffic weights** (e.g., 90% old, 10% new) for gradual rollout.
  4. **Monitor performance** and adjust weights as needed.
  5. For canary/preview users, direct requests to a specific variant using `TargetVariant`.

- **Canary Testing & Gradual Rollout**
  - Start with a small weight for the new model (e.g., 0% or 10%) and increase gradually as confidence grows.
  - Use `UpdateEndpointWeightsAndCapacities` to incrementally shift traffic.

- **User-Specific Routing**
  - For special user groups (e.g., preview users, region-based routing), set the `TargetVariant` header in the inference request to force routing to a specific model.
  - Application logic must determine when to set this header.

- **Endpoint Configuration Example (AWS CLI)**
  ```json
  "ProductionVariants": [
    {
      "VariantName": "OldModel",
      "ModelName": "old-model",
      "InitialVariantWeight": 0.7
    },
    {
      "VariantName": "TensorFlowModel",
      "ModelName": "tf-model",
      "InitialVariantWeight": 0.15
    },
    {
      "VariantName": "PyTorchModel",
      "ModelName": "pt-model",
      "InitialVariantWeight": 0.15
    }
  ]
  ```

- **API Operations**
  - `CreateEndpointConfig`: Define production variants and initial weights.
  - `UpdateEndpoint`: Point an existing endpoint to a new configuration.
  - `UpdateEndpointWeightsAndCapacities`: Adjust traffic weights for variants on a live endpoint.
  - `InvokeEndpoint`: Add `TargetVariant` parameter to direct a request to a specific model.

- **Batch Transform vs. Real-Time Endpoints**
  - Batch Transform is for offline, batch inference and **not suitable** for real-time A/B testing or canary deployments.
  - Real-time endpoints with production variants are required for live traffic splitting.

- **Model Versioning**
  - Each production variant can point to a different model version, enabling side-by-side evaluation.

- **Monitoring & Evaluation**
  - Monitor metrics (e.g., accuracy, latency) for each variant to determine which model performs best in production.

## Exam-Critical Points

- **Single Endpoint, Multiple Variants**
  - Use a **single SageMaker endpoint** with multiple production variants for A/B or canary testing. Avoid creating multiple endpoints and using external load balancers for this purpose.

- **Traffic Control Granularity**
  - **Variant weights** control global traffic split; `TargetVariant` allows per-request override for specific users or scenarios.

- **Correct API Usage**
  - `CreateEndpointConfig` and `UpdateEndpoint` are used to set up and switch endpoint configurations.
  - `UpdateEndpointWeightsAndCapacities` is used for live, incremental traffic shifting—**no downtime required**.

- **Common Misconceptions**
  - **Wrong:** Using multiple endpoints and ALB/NLB for A/B testing increases operational overhead and complexity.
  - **Wrong:** Batch Transform is for A/B testing—**it is not**; it's for batch jobs, not real-time inference.
  - **Wrong:** You must redeploy or replace endpoints to test new models—**you can update endpoint configs and weights instead**.

- **Decision Criteria**
  - Use production variants for real-time, in-place A/B or canary testing.
  - Use `TargetVariant` for user- or region-specific routing.
  - Use batch transform only for offline, non-real-time evaluation.

- **Technical Parameters**
  - `InitialVariantWeight` (in `CreateEndpointConfig`) and `DesiredWeight` (in `UpdateEndpointWeightsAndCapacities`) are key for traffic control.
  - `TargetVariant` (in `InvokeEndpoint`) is key for request-level routing.

- **Pattern for A/B Testing**
  1. Create new endpoint config with both models as variants.
  2. Update endpoint to use new config.
  3. Set weights (e.g., 90/10).
  4. Use `TargetVariant` for canary/preview users.
  5. Gradually shift weights as confidence increases.

- **Pattern for Canary Testing**
  - Deploy new variant with 0% or minimal weight.
  - Route specific users (e.g., preview group) via `TargetVariant`.
  - Gradually increase weight for general population.

- **Must-Know Facts**
  - **No downtime** when updating endpoint configs or weights.
  - **Monitoring** is essential—track variant-specific metrics.
  - **Rollback** is easy—reset weights or revert endpoint config.

- **Exam Traps**
  - Watch for options suggesting multiple endpoints, ALB/NLB, or Route 53 for A/B testing—**these are not best practice for SageMaker A/B testing**.
  - Ensure you understand the difference between **batch** and **real-time** inference in SageMaker.

## References

- [SageMaker A/B Testing Documentation](https://docs.aws.amazon.com/sagemaker/latest/dg/model-ab-testing.html)
- [UpdateEndpointWeightsAndCapacities API](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_UpdateEndpointWeightsAndCapacities.html)
- [SageMaker Endpoints](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.