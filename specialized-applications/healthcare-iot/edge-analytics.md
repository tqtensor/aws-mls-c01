# Edge Computing and Real-time Health Analytics

## Core Knowledge and Implementation Details

- **AWS IoT Greengrass for Edge Inference**  
  - Deploy ML models and Lambda functions directly onto edge devices (e.g., industrial PCs) using AWS IoT Greengrass.
  - Greengrass enables local inference, reducing dependency on internet connectivity and minimizing latency.
  - Supports running long-lived Lambda functions for continuous data processing (e.g., image capture and inference).

- **Amazon SageMaker for Scalable Model Training**  
  - Move large training datasets (e.g., years of labeled images) to Amazon S3 for scalable, cost-effective storage.
  - Use SageMaker for distributed, managed model training and evaluation, leveraging on-demand compute resources.
  - SageMaker endpoints are suitable for cloud-based inference but not ideal for low-connectivity or high-throughput edge scenarios.

- **SageMaker Neo for Model Optimization**  
  - Compile and optimize trained models with SageMaker Neo for deployment on resource-constrained edge devices.
  - Neo converts models into hardware-optimized binaries, improving inference speed and reducing device resource usage.

- **Edge Deployment Workflow**  
  1. Upload training data to S3.
  2. Train and evaluate model in SageMaker.
  3. Optimize model with SageMaker Neo.
  4. Deploy model to edge devices via AWS IoT Greengrass.
  5. Run inference locally; forward results to on-premises systems as needed.

- **Lambda Functions on Greengrass Core**  
  - Use Lambda functions for real-time processing (e.g., image capture, inference, result forwarding).
  - Lambda functions can be invoked by Greengrass components with captured data as input.

- **Bandwidth and Latency Considerations**  
  - Performing inference at the edge eliminates the need to upload high-frequency data (e.g., 1 image/sec/machine) to the cloud, avoiding bandwidth bottlenecks and high latency.
  - Only inference results (much smaller than raw images) need to be sent to central systems.

- **Cost Optimization**  
  - Edge inference avoids expensive network upgrades (e.g., AWS Direct Connect) and reduces cloud compute costs by offloading inference to local devices.
  - Training in the cloud (SageMaker) is more scalable and cost-effective than on-premises training for large datasets.

- **Use Cases**  
  - Real-time quality control in manufacturing with limited or unreliable internet connectivity.
  - Automated defect detection on production lines using computer vision models.
  - Any scenario requiring low-latency, high-throughput inference at the edge.

- **Model Deployment on Edge Devices**  
  - After optimization, models are deployed to Greengrass core devices, which can operate offline or with intermittent connectivity.
  - Greengrass supports a variety of hardware platforms and can manage model updates remotely.

- **Integration with On-Premises Systems**  
  - Edge devices can forward inference results directly to local web services or control systems, enabling immediate action (e.g., stopping faulty products).

- **Data Flow Example (from exam):**  
  - Image captured → Lambda on Greengrass → Local inference → Result sent to on-prem web service.

## Exam-Critical Points

- **Edge vs. Cloud Inference**  
  - Use edge inference (Greengrass + Lambda + Neo-optimized model) when low latency, high throughput, or limited connectivity is required.
  - Cloud endpoints (SageMaker hosting) are suitable only when reliable, high-bandwidth connectivity is available.

- **Training Location Decision**  
  - Train in the cloud (SageMaker) for scalability and cost efficiency, especially with large datasets.
  - On-premises training is less scalable and not recommended unless data cannot be moved to the cloud.

- **Model Optimization Requirement**  
  - Always use SageMaker Neo or similar tools to optimize models before deploying to edge devices for efficient inference.

- **Common Misconceptions**  
  - Increasing network bandwidth (e.g., Direct Connect) is not cost-effective for high-frequency, high-volume data uploads.
  - Compressing images before upload does not solve the fundamental bandwidth and latency issues for real-time inference needs.
  - Deploying models only on SageMaker endpoints does not address low-connectivity or edge requirements.

- **Service Differentiators**  
  - **AWS IoT Greengrass:** For local, offline/edge ML inference and Lambda execution.
  - **Amazon SageMaker:** For scalable, managed ML training and (optionally) cloud inference.
  - **SageMaker Neo:** For compiling and optimizing models for edge deployment.

- **Decision Tree for Exam Scenarios**  
  1. **Is real-time inference needed at the edge with limited connectivity?**  
     → Use SageMaker for training, Neo for optimization, Greengrass for edge deployment.
  2. **Is scalable training required?**  
     → Move data to S3, use SageMaker.
  3. **Is inference to be done in the cloud?**  
     → Use SageMaker endpoints (only if connectivity is not a concern).

- **Technical Details**  
  - Greengrass Lambda functions can be long-running and invoked with local data.
  - Model deployment to Greengrass is managed via AWS IoT console or CLI.
  - Inference results can be sent over local network, not requiring cloud round-trips.

- **Parameters & Configurations**  
  - Ensure edge devices meet hardware requirements for Greengrass and model size.
  - Configure Greengrass groups and Lambda functions for continuous operation.
  - Use S3 for centralized, scalable data storage and model artifact management.

- **Best Practices**  
  - Always optimize models for the target hardware before edge deployment.
  - Minimize data sent over the network; send only inference results, not raw data.
  - Monitor edge device health and update models remotely as needed.

## References

- [AWS IoT Greengrass ML Inference Documentation](https://docs.aws.amazon.com/greengrass/v1/developerguide/ml-inference.html)
- [SageMaker Neo Documentation](https://docs.aws.amazon.com/sagemaker/latest/dg/neo.html)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.