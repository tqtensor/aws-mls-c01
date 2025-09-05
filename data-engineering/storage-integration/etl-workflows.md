# ETL & Data Lake Workflows

## Amazon S3 as Data Lake Storage

### Foundational Role
- S3 is the foundational storage layer for serverless data lakes
- Supports storing raw, processed, and transformed data in various formats (CSV, Parquet, etc.)
- Integrates natively with AWS Glue, Athena, Redshift Spectrum, and Data Exchange

## AWS Glue for ETL and Data Cataloging

### Glue Crawler
- **Purpose**: Scans S3 data to infer schema and populate the AWS Glue Data Catalog
- **Capabilities**: Automatically detects new data and schema changes
- **Integration**: Enables Athena and Redshift Spectrum to query S3 data using discovered metadata
- **Important**: Crawler only discovers schema and populates the Data Catalog; does NOT transform or convert data formats

### Glue ETL Jobs
- **Purpose**: Serverless Spark-based jobs for data transformation, enrichment, and format conversion (e.g., CSV to Parquet)
- **Triggers**: Can be triggered by AWS Lambda for event-driven workflows
- **Output**: Supports writing output back to S3 in optimized formats (e.g., Parquet for analytics)
- **Scaling**: Scales automatically for ETL jobs; serverless Spark under the hood

### Glue Development Endpoints
- Allow interactive development and debugging of ETL scripts
- Accessible from SageMaker notebooks within a VPC
- Create SageMaker notebooks attached to the Glue development endpoint (via Glue console)
- Assign appropriate IAM roles/policies for access

## AWS Glue Data Catalog

### Core Functions
- Centralized, managed metadata repository for S3 data
- Acts as a drop-in replacement for Apache Hive Metastore
- Enables data discovery, schema evolution, and integration with Athena/Redshift Spectrum
- Always use the Glue Data Catalog for metadata management in serverless data lakes

## Amazon Athena

### Query Capabilities
- Serverless, interactive SQL querying on S3 data using the Glue Data Catalog
- Supports querying multiple formats (CSV, Parquet, ORC, JSON)
- No infrastructure to manage; pay-per-query

## Amazon Redshift Spectrum

### Extended Analytics
- Extends Redshift to query S3 data directly using external tables defined in the Glue Data Catalog
- Useful for combining warehouse and data lake analytics

## AWS Lambda for Event-Driven ETL

### Orchestration Role
- Triggers Glue ETL jobs in response to S3 events (e.g., new file arrival)
- Enables fully serverless, event-driven data pipelines
- Lambda max execution time: 15 minutes (useful for orchestration, not heavy processing)
- Use for event-driven orchestration (e.g., S3 PUT triggers)

## Amazon QuickSight

### Business Intelligence
- Serverless BI tool for reporting and visualization
- Connects directly to Athena for interactive dashboards on S3 data

## AWS Data Exchange

### Third-Party Data Integration
- Allows subscribing to third-party data products, which can be delivered to S3
- S3 events can trigger downstream ETL pipelines (e.g., via Lambda and Glue)

## IAM Roles and Policies

### Security Requirements
- Required for SageMaker notebooks and Glue jobs to access S3, Glue Catalog, and other AWS resources securely
- Use IAM roles with least privilege for all ETL and analytics components

## Data Format Conversion

### Best Practices
- Use Glue ETL jobs (not crawlers) to convert large datasets (e.g., CSV to Parquet) with minimal effort
- Parquet is preferred for analytics due to columnar storage and compression
- Use Parquet/ORC for analytics workloads to optimize performance and cost

## Cost-Effective, Serverless Patterns

### Service Selection
- Prefer serverless (Glue, Athena, Lambda, QuickSight) over managed clusters (EMR, Redshift) for flexibility, scalability, and lower operational overhead
- Use event-driven triggers (S3 events + Lambda) to automate ETL workflows

## Key Exam Points

### Service Differentiation

#### Glue Crawler vs. Glue ETL Job
- **Crawler**: Only discovers schema and populates the Data Catalog; does NOT transform or convert data formats
- **ETL Job**: Performs actual data transformation, enrichment, and format conversion

#### Event-Driven ETL Triggers
- Use **Lambda** for event-driven orchestration (e.g., S3 PUT triggers)
- **CloudWatch Alarms** are for monitoring/alerting, not for direct event-driven ETL triggers
- **AWS Batch** is not serverless and is less suitable for event-driven ETL in data lake scenarios

### Serverless vs. Managed Services
- **Glue, Athena, Lambda, QuickSight**: Fully serverless, minimal infrastructure management
- **EMR, Redshift, Batch, External Hive Metastore**: Require cluster management, not serverless, higher operational overhead

### Data Catalog Choices
- **Glue Data Catalog**: Managed, serverless, integrates with Athena/Redshift Spectrum
- **External Hive Metastore**: Not serverless, more complex to manage

### SageMaker and Glue Integration
To access Glue ETL scripts from SageMaker notebooks in a VPC:
1. Create a **Glue development endpoint** in the VPC
2. Create SageMaker notebooks attached to the Glue development endpoint (via Glue console)
3. Assign appropriate IAM roles/policies for access

### Data Format Conversion at Scale
- For large datasets (e.g., 20 TB CSV to Parquet), use a **Glue ETL job** with a simple script
- Do NOT use Glue Crawler for format conversion; it only catalogs data

### Cost Optimization
- Avoid unnecessary services (e.g., Kinesis, Redshift) unless required
- Use serverless, event-driven patterns (S3 event → Lambda → Glue ETL) for cost-effective, scalable ETL

### Common Misconceptions
- Glue Crawler does NOT convert data formats
- CloudWatch Alarms are NOT used for event-driven ETL triggers
- AWS Batch and EMR are NOT serverless; avoid unless specifically required for custom processing

### Decision Trees for Exam Scenarios
- **Need serverless, flexible, low-code ETL/data lake**: Glue + Athena + QuickSight
- **Need event-driven ETL on S3**: S3 event → Lambda → Glue ETL job
- **Need to convert file formats at scale**: Glue ETL job, not crawler
- **Need to join external data (e.g., Data Exchange) with business data**: Use Glue ETL job triggered by S3 event, write results to S3, query with Athena

### Technical Limits
- **Lambda**: 15 min max execution time (use for orchestration, not heavy ETL)
- **Glue**: Scales automatically for ETL jobs; serverless Spark under the hood

## Implementation Patterns

### Event-Driven ETL Pipeline
1. New data arrives in S3
2. S3 event triggers Lambda function
3. Lambda orchestrates Glue ETL job
4. Glue ETL job processes and transforms data
5. Output stored back to S3 in optimized format
6. Athena queries processed data via Glue Data Catalog

### Data Lake Setup
1. Use S3 for data storage (raw and processed)
2. Implement Glue Crawlers for schema discovery
3. Use Glue ETL jobs for data transformation
4. Set up Glue Data Catalog for metadata management
5. Enable Athena for SQL querying
6. Connect QuickSight for visualization

## References
- [AWS Glue and Athena Integration](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html)
- [Glue Crawler vs. ETL Job](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html)
- [Event-driven ETL with Lambda and Glue](https://docs.aws.amazon.com/glue/latest/dg/automating-awsglue-with-cloudwatch-events.html)
- [SageMaker and Glue Dev Endpoint Integration](https://docs.aws.amazon.com/glue/latest/dg/dev-endpoint-tutorial-sage.html)

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.