# Supervised Text Classification

## AWS Services for Text Classification

### Amazon SageMaker BlazingText
Optimized for fast, scalable supervised text classification (multi-class/multi-label). Supports both text classification and Word2Vec modes.

### Amazon Comprehend Custom Classification
Managed NLP service for custom document classification and sentiment analysis. Requires labeled data and supports rapid deployment with minimal coding.

### Amazon SageMaker Built-in Algorithms
Includes BlazingText, CatBoost (tabular data), LDA/NTM (topic modeling, not classification), and seq2seq (text generation, not classification).

## Implementation Steps for Multi-Class Text Classification
1. **Data Preparation**: Collect and clean labeled text data (e.g., user feedback, reviews). Ensure each sample is assigned to a fixed category
2. **Preprocessing**: Remove incomplete samples or impute missing fields if necessary. Tokenize and normalize text
3. **Model Selection**:
   - Use **BlazingText (TextClassification mode)** for supervised classification tasks in SageMaker
   - Use **Comprehend Custom Classification** for rapid, no-code deployment when time-constrained
4. **Training**:
   - For BlazingText: Prepare data in the required format (`__label__<category> <text>` per line)
   - For Comprehend: Upload labeled data as an augmented manifest file
5. **Evaluation**: Assess model accuracy, precision, recall, and F1-score using a validation set
6. **Deployment**: Deploy as a SageMaker endpoint or Comprehend classifier for real-time inference

## Data Handling Techniques

### Handling Missing Data in Time Series
- Use **linear interpolation** to impute missing values in time series datasets (e.g., daily sales). This is critical when >10% of data is missing
- Smoothing (e.g., moving averages) can help with seasonality but does not address missing data directly

### Configuration Options
- **BlazingText Parameters**: `mode='supervised'`, `epochs`, `learning_rate`, `min_count`, `vector_dim`
- **Comprehend Custom Classification**: Requires at least 50 samples per class; supports multi-class and multi-label classification

## Implementation Examples

### BlazingText Training (SageMaker)
```python
from sagemaker import get_execution_role
from sagemaker.amazon.amazon_estimator import get_image_uri
import sagemaker

role = get_execution_role()
container = get_image_uri(boto3.Session().region_name, 'blazingtext')

estimator = sagemaker.estimator.Estimator(
    container,
    role,
    train_instance_count=1,
    train_instance_type='ml.c4.2xlarge',
    output_path='s3://<your-bucket>/output',
    sagemaker_session=sagemaker.Session()
)

estimator.set_hyperparameters(mode='supervised', epochs=5, min_count=2, learning_rate=0.05, vector_dim=100)
estimator.fit({'train': 's3://<your-bucket>/train.txt'})
```

### Comprehend Custom Classification
```bash
aws comprehend create-document-classifier \
  --document-classifier-name my-classifier \
  --data-access-role-arn arn:aws:iam::<account-id>:role/<role-name> \
  --input-data-config S3Uri=s3://<your-bucket>/manifest.json \
  --language-code en
```

## Common Use Cases
- **Customer Feedback Categorization**: Automate classification of free-text feedback into fixed categories (UI issues, performance, feature requests)
- **Product Review Analysis**: Identify reviews expressing specific concerns (e.g., durability) using labeled review data
- **Sales Forecasting**: Impute missing daily sales data before training forecasting models

## Time Constraints
For rapid prototyping (e.g., 2-day turnaround), prefer managed services like **Amazon Comprehend Custom Classification** over custom model development.

## Exam-Critical Points

### Key Differentiators
- **BlazingText vs. Comprehend**: BlazingText is for scalable, customizable ML workflows in SageMaker; Comprehend is a managed NLP service for quick, no-code classification
- **LDA/NTM vs. BlazingText/Comprehend**: LDA/NTM are for unsupervised topic modeling, not supervised classification
- **Word2Vec Mode in BlazingText**: Used for generating word embeddings, not for classification. Use `mode='supervised'` for classification tasks

### Common Misconceptions & Gotchas
- **BlazingText Word2Vec Mode**: Does NOT perform classification; only generates embeddings
- **Seq2Seq Models**: Used for text generation (e.g., translation), NOT for classification
- **CatBoost**: Designed for tabular data, not for text classification
- **Smoothing vs. Imputation**: Smoothing addresses seasonality/noise, but missing data must be imputed first for accurate time series forecasting

### Decision Patterns for Exam Scenarios
- **If labeled text data is available and rapid deployment is needed**: Use Amazon Comprehend Custom Classification
- **If scalable, customizable ML workflow is required**: Use SageMaker BlazingText (TextClassification mode)
- **If the task is topic modeling (unsupervised)**: Use LDA or NTM
- **If missing data in time series is significant (>10%)**: Impute using linear interpolation before model training

### Must-Know Technical Details
- **BlazingText Input Format**: Each line must start with `__label__<category>` followed by the text
- **Comprehend Custom Classification**: Requires an augmented manifest file with labeled data
- **Minimum Data Requirements**: Comprehend needs at least 50 samples per class
- **Sales Forecasting**: Missing data must be imputed (e.g., linear interpolation) before applying smoothing or training forecasting models

### Exam Traps
- Avoid choosing topic modeling algorithms (LDA, NTM) for supervised classification tasks
- Do not select seq2seq or Word2Vec modes for classification problems
- Always address missing data before applying other preprocessing steps in time series forecasting

### Best Practices
- Always preprocess and clean data before training (handle missing values, normalize text)
- Choose managed services for rapid prototyping and when time/resources are limited
- Validate model performance using appropriate metrics (accuracy, F1-score) on a holdout set

## References
- [BlazingText Text Classification](https://docs.aws.amazon.com/sagemaker/latest/dg/blazingtext.html)
- [Amazon Comprehend Custom Classification](https://docs.aws.amazon.com/comprehend/latest/dg/how-document-classification.html)
- [Time Series Data Imputation](https://docs.aws.amazon.com/forecast/latest/dg/data-prep.html)

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.