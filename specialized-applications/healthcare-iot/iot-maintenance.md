# IoT Sensor Data and Maintenance

## Core Knowledge and Implementation Details

- **Edge Inference for Unreliable Connectivity**
  - Use **AWS IoT Greengrass** to deploy ML models at the edge (factory/facility) for near-real-time inference when internet connectivity is unreliable.
  - Compile models for edge devices using **SageMaker Neo** for optimized performance on hardware like Nvidia Jetson.
  - Typical workflow: Train model in SageMaker → Compile with Neo → Deploy to Greengrass → Run inference locally.

- **Scalable IoT Data Ingestion**
  - Ingest high-velocity telemetry data from remote devices using **MQTT protocol** to **AWS IoT Core**.
  - Use **AWS IoT Core Rules** to route incoming MQTT messages directly to **Amazon Kinesis Data Firehose**.
  - Configure Firehose to deliver data to **Amazon S3** for scalable, durable storage.

- **Real-Time Data Transformation During Ingestion**
  - Use **Kinesis Data Firehose** with S3 destination; configure Firehose to invoke an **AWS Lambda** function for inline data transformation (e.g., convert raw data to CSV).
  - Enable **source record backup** in Firehose to store both raw (pre-transformation) and failed transformation records in S3 for audit/human review.
  - Example Firehose configuration:
    ```json
    {
      "DeliveryStreamType": "DirectPut",
      "S3DestinationConfiguration": { ... },
      "ProcessingConfiguration": {
        "Enabled": true,
        "Processors": [
          {
            "Type": "Lambda",
            "Parameters": [ ... ]
          }
        ]
      },
      "SourceRecordBackup": {
        "Enabled": true,
        "S3BackupMode": "AllData"
      }
    }
    ```

- **Data Preprocessing & Outlier Removal**
  - Use **Amazon SageMaker Data Wrangler** for low-operational-overhead data cleaning.
  - Apply **anomaly detection visualization** in Data Wrangler to identify outliers; add a transformation step to remove them before model training.
  - Data Wrangler supports exporting flows as scripts/pipelines for automation.

- **Predictive Maintenance Data Requirements**
  - ML models require **high-granularity historical sensor data** (e.g., 3+ years) and labeled failure events for effective predictive maintenance.
  - Ensure data covers **most common failure types** relevant to the equipment being monitored.

- **IoT Data Storage Best Practices**
  - Store raw sensor data and transformed/cleaned data in separate S3 buckets or prefixes for traceability and compliance.
  - Use S3 versioning and lifecycle policies to manage data retention and cost.

- **Service Selection Criteria**
  - Use **IoT Greengrass** for edge inference when latency and connectivity are critical.
  - Use **IoT Core + Firehose** for scalable, secure ingestion of telemetry data to S3.
  - Prefer **Firehose + Lambda** for inline transformation and error handling during ingestion.

- **Common IoT Sensor Data Types**
  - Typical sensor readings: temperature, voltage, vibration, RPM, pressure, tension, energy consumption.
  - Data points per device can be large (e.g., 200+ attributes per machine).

- **Transformation Failure Handling**
  - Configure Firehose to route failed transformation records to a dedicated S3 prefix/bucket for manual inspection and remediation.

- **Batch vs. Real-Time Processing**
  - Batch jobs (e.g., SageMaker batch transform) are not suitable for near-real-time inference or latency-sensitive scenarios.
  - Real-time/near-real-time solutions require edge or streaming architectures.

## Exam-Critical Points

- **Edge vs. Cloud Inference**
  - **IoT Greengrass** is the go-to for edge inference when internet is unreliable or latency is critical.
  - **SageMaker endpoints** require reliable connectivity; not suitable for disconnected/remote sites.

- **Kinesis Data Streams vs. Firehose**
  - **Kinesis Data Streams** cannot write directly to S3; requires Firehose or custom consumers.
  - **Kinesis Data Firehose** natively delivers to S3 and supports inline Lambda transformations and error handling.

- **IoT Core Integration**
  - **IoT Core Rules** can route MQTT data directly to Firehose (not to Kinesis Data Streams for S3 delivery).
  - HTTP APIs/EC2-based ingestion are not scalable or optimal for IoT telemetry.

- **Data Wrangler vs. Lookout for Equipment**
  - **Data Wrangler** is preferred for general-purpose outlier detection and removal in preprocessing.
  - **Lookout for Equipment** is specialized for anomaly detection in time-series equipment data, but not for generic outlier removal before model training.

- **Transformation Error Handling**
  - Firehose’s **source record backup** and **error prefix** features allow for easy segregation of raw and failed records.
  - Always enable these options when transformation reliability is a concern.

- **Data Requirements for ML**
  - High granularity and coverage of failure types in historical data are essential for successful predictive maintenance models.
  - Lack of data or missing failure types reduces model effectiveness.

- **Rule-Based vs. ML-Based Solutions**
  - If simple rule-based thresholds suffice for failure prediction, ML may not add value.
  - ML is justified when patterns are complex or not easily captured by rules.

- **Operational Overhead Considerations**
  - Prefer managed services (Firehose, Data Wrangler) over custom solutions (Kafka + ECS, manual EC2 ingestion) for lower operational burden.

- **Common Misconceptions**
  - Kinesis Data Streams can’t deliver directly to S3.
  - Firehose can invoke Lambda for transformation, but not Glue for real-time transformation.
  - Batch processing is not “real-time” and may not meet latency requirements.

- **Decision Tree for IoT Predictive Maintenance Architectures**
  1. **Is connectivity reliable?**
     - Yes: Cloud inference (SageMaker endpoint).
     - No: Edge inference (IoT Greengrass).
  2. **Is ingestion high-velocity/IoT?**
     - Yes: IoT Core + Firehose to S3.
     - No: Consider batch or manual ingestion.
  3. **Is transformation required during ingestion?**
     - Yes: Firehose + Lambda.
     - No: Direct delivery to S3.

## Must-Know AWS Services for IoT Predictive Maintenance

- **AWS IoT Greengrass** - Edge computing and model deployment
- **Amazon SageMaker** - Model training, Data Wrangler, and Neo optimization
- **AWS IoT Core** - MQTT protocol and message routing
- **Amazon Kinesis Data Firehose** - Scalable data ingestion
- **AWS Lambda** - Real-time data transformation
- **Amazon S3** - Durable data storage

## References

- [AWS IoT for Predictive Maintenance](https://aws.amazon.com/blogs/iot/using-aws-iot-for-predictive-maintenance/)
- [Kinesis Data Firehose Record Transformation](https://docs.aws.amazon.com/firehose/latest/dev/data-transformation.html)
- [SageMaker Data Wrangler Anomaly Detection](https://docs.aws.amazon.com/sagemaker/latest/dg/data-wrangler-analyses.html#data-wrangler-time-series-anomaly-detection)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.