# Sentiment Analysis

## Amazon Comprehend for Sentiment Analysis

**Amazon Comprehend** is a fully managed NLP service for sentiment detection (positive, negative, neutral, mixed), entity recognition, key phrase extraction, and topic modeling.

### API Operations
- `DetectSentiment`: Synchronous, single document
- `BatchDetectSentiment`: Synchronous, up to 25 documents per call
- `StartSentimentDetectionJob`: Asynchronous, large-scale batch processing via S3 input/output

**Best Practice:** For large datasets (e.g., 1M+ documents), use `StartSentimentDetectionJob` with S3 for fastest, most scalable processing.

### Processing Pipeline Architecture

#### Serverless Processing Pipeline
- **Trigger**: Use S3 event notifications to invoke AWS Lambda when new social media posts are added
- **Processing**: Lambda calls Amazon Comprehend to analyze sentiment for each post
- **Storage/Monitoring**: Store sentiment results in S3 and/or publish custom metrics to Amazon CloudWatch
- **Alerting**: Use CloudWatch Alarms to notify analysts when sentiment trends cross defined thresholds

#### Visualization & Trend Monitoring
- Store sentiment scores as custom CloudWatch metrics for real-time dashboards and alarms
- Use CloudWatch dashboards to visualize sentiment trends over time

### Infrastructure Best Practices

#### Minimizing Infrastructure & Data Science Overhead
- Prefer managed services (Comprehend, Lambda, S3, CloudWatch) over custom ML models (e.g., SageMaker) for rapid deployment and minimal maintenance
- Avoid unnecessary components (e.g., DynamoDB, custom endpoints) unless required for business logic

#### Batch Processing Limits
- `BatchDetectSentiment` API: Max 25 documents per call
- For very large datasets, orchestrating Lambda/Step Functions with `BatchDetectSentiment` is possible but less efficient than using the asynchronous job API

## Text Preprocessing and Feature Extraction

### Text Preprocessing for Model Accuracy
When facing rich vocabulary and low word frequency, use feature extraction techniques like **TF-IDF (Term Frequency-Inverse Document Frequency)** to emphasize informative words and reduce noise.

Scikit-learn's `TfidfVectorizer` is a standard tool for this purpose in custom ML pipelines.

### Alternative Preprocessing Tools
- **NLTK Stemming & Stop Word Removal**: Reduces vocabulary size but may not address low-frequency word issues as directly as TF-IDF
- **BlazingText (SageMaker)**: Can be used for text classification and word embeddings, but not the fastest or simplest for sentiment analysis compared to Comprehend

## SageMaker BlazingText
- Supports supervised text classification and unsupervised word embedding (Word2Vec)
- Not the preferred choice for rapid sentiment analysis unless custom modeling is required

## Additional Services

### Entity & Syntax Analysis
Amazon Comprehend provides entity and syntax APIs, but these are not directly used for sentiment scoring.

### CloudWatch Integration
- Custom metrics can be created via Lambda to track sentiment scores
- CloudWatch Alarms can be configured to trigger notifications or automated actions based on metric thresholds

### SNS vs. CloudWatch Alarms
SNS is used for notifications, but CloudWatch Alarms can also trigger notifications directly (email, SMS, Lambda, etc.) without SNS.

## Exam-Critical Points

### Service Selection Guidelines

#### Comprehend vs. SageMaker for Sentiment Analysis
- Use **Amazon Comprehend** for out-of-the-box sentiment analysis with minimal setup
- Use **SageMaker** (e.g., BlazingText) only if you need custom models or advanced tuning

#### Batch vs. Real-Time Processing
- For large datasets, always prefer Comprehend's asynchronous batch jobs (`StartSentimentDetectionJob`) over synchronous APIs
- Synchronous APIs (`DetectSentiment`, `BatchDetectSentiment`) are suitable for real-time or small-scale use cases

### Key Decision Patterns

#### Decision Tree for Service Selection
- **Need rapid, low-maintenance sentiment analysis?** → Use Comprehend
- **Processing large datasets?** → Use Comprehend's asynchronous batch job with S3
- **Need custom model or embeddings?** → Use SageMaker (BlazingText, etc.)
- **Need to monitor trends/alert on sentiment?** → Store results in CloudWatch metrics and set up alarms

#### Lambda + Comprehend Pattern
S3 triggers Lambda → Lambda calls Comprehend → Results stored in S3/CloudWatch → CloudWatch alarms for notifications

### Technical Specifications

#### Parameter Limits
- `BatchDetectSentiment`: Max 25 documents per call
- `StartSentimentDetectionJob`: No practical limit for large datasets (input via S3)

#### CloudWatch Integration
- It is valid to store sentiment results as custom CloudWatch metrics for monitoring and alerting
- CloudWatch Alarms can trigger notifications (email, SMS), Lambda functions, or other automated responses directly

### Best Practices and Pitfalls

#### Avoid Over-Engineering
Do not introduce unnecessary infrastructure (e.g., DynamoDB, custom endpoints) if the requirement is to minimize resources and complexity.

#### TF-IDF for Vocabulary Issues
When the dataset has a rich vocabulary and low word frequency, **TF-IDF** is the best tool to improve model accuracy by down-weighting common words and up-weighting rare, informative words.

#### Common Misconceptions
- **BlazingText** is not the fastest or simplest solution for sentiment analysis if a managed service like Comprehend is available
- **Entity/Syntax Analysis** does not directly improve sentiment model accuracy for the described problem
- **BatchDetectSentiment** is limited to 25 documents per call—do not attempt to process massive datasets with it directly

#### Exam Gotchas
- Watch for options that add unnecessary infrastructure (DynamoDB, custom endpoints)
- Recognize that storing metrics in CloudWatch is valid for monitoring/alerting
- For preprocessing, TF-IDF is the correct tool for rich/rare vocabulary issues, not stemming or stop word removal alone

## Implementation Examples

### Sample Lambda Function for S3 → Comprehend → CloudWatch
```python
import boto3

comprehend = boto3.client('comprehend')
cloudwatch = boto3.client('cloudwatch')

def lambda_handler(event, context):
    # Assume event contains S3 object info
    text = get_text_from_s3(event)
    sentiment = comprehend.detect_sentiment(Text=text, LanguageCode='en')
    score = sentiment['SentimentScore']['Positive']  # Example: positive score
    cloudwatch.put_metric_data(
        Namespace='SentimentAnalysis',
        MetricData=[{
            'MetricName': 'PositiveSentiment',
            'Value': score,
            'Unit': 'None'
        }]
    )
```

## References
- [Amazon Comprehend API Docs](https://docs.aws.amazon.com/comprehend/latest/dg/API_Reference.html)
- [CloudWatch Custom Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html)
- [SageMaker BlazingText](https://docs.aws.amazon.com/sagemaker/latest/dg/blazingtext.html)
- [Scikit-learn TF-IDF Vectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.