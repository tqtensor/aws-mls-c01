# Stream & Real-time Data Processing

## Amazon Kinesis Data Firehose

### Core Capabilities
- Fully managed, serverless service for real-time data ingestion and delivery
- Buffers incoming data (configurable: S3 buffer size 1–128 MB, buffer interval 60–900 sec)
- Supports built-in transformation from JSON to columnar formats (Apache Parquet/ORC) using AWS Glue Data Catalog schema
- Delivers data to Amazon S3, Redshift, OpenSearch, or custom HTTP endpoints
- No code required for basic ingestion and transformation; integrates with Glue for schema management
- Best for managed, automatic buffering, transformation, and delivery in simple, serverless pipelines

### Record Format Conversion
- Firehose record format conversion (JSON → Parquet/ORC) requires a schema in Glue Data Catalog
- Enable `DataFormatConversionConfiguration` with schema reference to Glue Data Catalog

## AWS Glue Data Catalog

### Role in Streaming
- Centralized metadata repository for data schemas
- Required for Kinesis Data Firehose record format conversion (JSON → Parquet/ORC)
- Enables Athena to query S3 data using SQL
- Schema configuration is referenced by Firehose for transformation

## Amazon Athena

### Query Integration
- Serverless, interactive SQL querying directly on S3 data
- Requires schema in Glue Data Catalog for structured queries
- Connects to BI tools (Tableau, QuickSight) via JDBC/ODBC connectors
- Supports querying of Parquet/ORC formats for performance and cost efficiency

## Amazon Kinesis Data Analytics

### Real-time Processing
- Real-time stream processing using SQL or Apache Flink
- Can ingest data from Kinesis Data Streams or Firehose
- Supports windowed operations (e.g., 10-minute running window for event aggregation)
- Built-in **Random Cut Forest (RCF)** algorithm for anomaly detection in time-series data
- Outputs can be delivered to S3 via Firehose for offline analysis
- Use for sliding/running window aggregations and real-time transformations

## Amazon Kinesis Data Streams

### Raw Streaming
- Real-time, scalable data streaming service
- Used for ingesting high-velocity event data (e.g., user interactions, IoT metrics)
- Integrates with Kinesis Data Analytics for transformation and analysis
- More control compared to Firehose, integrates with Data Analytics for custom processing

## AWS Data Pipeline

### Batch Processing
- Managed ETL orchestration service for batch data movement and transformation
- Suitable for scheduled (e.g., hourly) data feeds into EMR MapReduce jobs
- Can trigger EMR clusters for data cleaning and feature engineering
- Best for scheduled/batch (hourly) data movement

## Amazon EMR

### Large-scale Processing
- Managed Hadoop/Spark cluster for large-scale data processing
- Supports ingestion from Kinesis Data Streams and Data Pipeline
- Ideal for running MapReduce jobs for cleaning, transformation, and feature engineering

## AWS Glue Jobs

### Serverless ETL
- Serverless ETL jobs using PySpark or Python
- Suitable for large-scale, multi-step data pipelines (clean, transform, enrich, compress)
- Eliminates need for EC2/server management
- Can process terabytes of data efficiently and store results in S3

## AWS Lambda

### Event-driven Processing
- Serverless compute for event-driven processing
- 15-minute max execution time per invocation (not suitable for long-running ETL)
- Can be triggered by S3 events, Kinesis Streams, or Step Functions
- Not recommended for processing large datasets or long-running scripts

## Amazon Managed Streaming for Apache Kafka (MSK)

### Kafka Management
- Managed Kafka clusters for streaming ingestion
- More operational overhead compared to Kinesis; not required for most ML streaming scenarios

## Key Exam Points

### Service Selection

#### Kinesis Data Firehose vs. Kinesis Data Streams
- **Firehose**: Managed, automatic buffering, transformation, and delivery; best for simple, serverless pipelines
- **Streams**: Raw streaming, more control, integrates with Data Analytics for custom processing

#### Data Processing Comparison
- **Athena**: Serverless SQL on S3, no infrastructure, best for ad-hoc queries
- **Redshift**: Data warehouse, requires cluster setup, not ideal for direct streaming ingestion
- **EMR**: Managed Hadoop/Spark, best for batch/complex transformations

### Technical Requirements

#### Glue Data Catalog Requirement
- Firehose record format conversion (JSON → Parquet/ORC) requires a schema in Glue Data Catalog
- Athena queries on S3 data also require Glue schema

#### Lambda Limitations
- 15-minute execution time per function; unsuitable for processing scripts that run >15 min or large ETL jobs
- Not recommended for multi-hour or terabyte-scale data pipelines

### Streaming Analytics

#### Kinesis Data Analytics for Real-time Windowing
- Use for sliding/running window aggregations (e.g., 10-min event windows)
- SQL or Flink applications can process and transform streams in real time

#### Random Cut Forest (RCF) for Anomaly Detection
- Built-in to Kinesis Data Analytics for streaming anomaly detection
- Also available in SageMaker for batch/offline analysis

### Data Pipeline Selection

#### Data Pipeline vs. Kinesis for Feeding EMR
- **Data Pipeline**: Best for scheduled/batch (hourly) data movement
- **Kinesis**: Best for near-real-time/streaming data feeds

### Operational Considerations

#### Operational Effort
- Managed/serverless services (Glue, Firehose, Athena, Kinesis Analytics) minimize operational overhead
- Avoid EC2, manual server management, and custom orchestration for exam scenarios

#### Common Gotchas
- S3 is for storage, not ingestion; cannot be used for real-time streaming ingestion
- Lambda cannot process long-running or large-scale ETL jobs due to time/memory limits
- Kafka/MSK introduces unnecessary operational complexity unless specifically required

### Decision Tree for Streaming Data Processing

1. **Real-time ingestion & transformation?** → Kinesis Data Streams + Kinesis Data Analytics (windowing, transformation)
2. **Need to buffer and convert to columnar format?** → Kinesis Data Firehose + Glue Data Catalog → S3
3. **Need SQL queries & BI integration?** → Athena on S3 (with Glue schema)
4. **Batch/hourly data movement?** → AWS Data Pipeline → EMR
5. **Large-scale ETL, eliminate servers?** → AWS Glue Jobs (PySpark)

### Technical Parameters
- **Firehose S3 buffer size**: 1–128 MB; buffer interval: 60–900 sec
- **Lambda max execution**: 15 min
- **Athena**: Requires Glue Data Catalog schema for S3 queries
- **Kinesis Data Analytics**: Supports SQL/Flink, windowed operations, and RCF anomaly detection

## Implementation Examples

### Kinesis Data Firehose Configuration
```json
{
  "DeliveryStreamType": "DirectPut",
  "ExtendedS3DestinationConfiguration": {
    "BucketARN": "arn:aws:s3:::my-bucket",
    "BufferingHints": {
      "SizeInMBs": 128,
      "IntervalInSeconds": 300
    },
    "DataFormatConversionConfiguration": {
      "SchemaConfiguration": {
        "RoleARN": "arn:aws:iam::123456789012:role/firehose_delivery_role",
        "CatalogId": "123456789012",
        "DatabaseName": "my_glue_db",
        "TableName": "my_table",
        "Region": "us-east-1"
      },
      "InputFormatConfiguration": {
        "Deserializer": {
          "OpenXJsonSerDe": {}
        }
      },
      "OutputFormatConfiguration": {
        "Serializer": {
          "ParquetSerDe": {}
        }
      },
      "Enabled": true
    }
  }
}
```

## Service Summary Table

| Use Case                        | Service(s)                       | Key Config/Feature                |
|----------------------------------|----------------------------------|-----------------------------------|
| Real-time ingestion & transform  | Kinesis Data Streams + Analytics | Windowed SQL/Flink, RCF           |
| Buffer & convert to Parquet/ORC  | Kinesis Data Firehose + Glue     | DataFormatConversion, S3 delivery |
| SQL queries & BI dashboards      | Athena + Glue Data Catalog       | JDBC/ODBC, Parquet/ORC            |
| Batch/hourly ETL                 | Data Pipeline + EMR              | Scheduled triggers                |
| Large-scale ETL, serverless      | AWS Glue Jobs (PySpark)          | No server management              |

## Best Practices

### Service Integration
- Always use managed/serverless services for minimal operational effort
- Know the integration points: Firehose ↔ Glue ↔ S3 ↔ Athena
- Understand service limitations (Lambda timeout, S3 for storage only)

### Processing Patterns
- For real-time windowed transformations, prefer Kinesis Data Analytics
- For batch ETL, use Data Pipeline or Glue Jobs
- For anomaly detection in streams, use Kinesis Data Analytics RCF

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.