# Stop Words & Data Cleaning

## AWS Services for NLP Preprocessing

### Amazon SageMaker
Used for custom ML model training and hosting. Supports built-in algorithms (e.g., NTM, LDA) and custom frameworks via Deep Learning Containers (TensorFlow, PyTorch, MXNet).

### Amazon Comprehend
Managed NLP service for tasks like part-of-speech tagging, key phrase extraction, entity recognition, sentiment analysis. Does **not** support bring-your-own-model for classification.

### AWS Deep Learning Containers
Pre-built Docker images for ML frameworks (e.g., MXNet) to deploy custom models on SageMaker.

## Stop Words Removal

Use Python libraries (e.g., `scikit-learn`'s `CountVectorizer`) to remove stop words during text preprocessing.

```python
from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer(stop_words='english')
X = vectorizer.fit_transform(corpus)
```

Replace raw data in S3 with processed output to ensure downstream models (e.g., NTM) do not recommend stop words as tags.

## Feature Extraction: TF-IDF

**Term Frequency-Inverse Document Frequency (TF-IDF)** is the standard for capturing word importance and relevance in document search.

### Components
- **TF**: Frequency of a word in a document, possibly normalized by document length
- **IDF**: Logarithmic measure of how rare a word is across the corpus
- **TF-IDF Score**: `TF(word, doc) * IDF(word, corpus)`

Use TF-IDF to highlight articles where queried words are most important.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
vectorizer = TfidfVectorizer(stop_words='english')
X = vectorizer.fit_transform(corpus)
```

## Topic Modeling vs. TF-IDF

### LDA (Latent Dirichlet Allocation)
Unsupervised topic modeling, not ideal for word-level relevance in search scenarios.

### TF-IDF
Preferred for document search and relevance ranking.

## Custom Classification Workflows

For custom classifiers (e.g., built with Apache MXNet), use AWS Deep Learning Containers on SageMaker for deployment.

Preprocessing (e.g., part-of-speech tagging, key phrase extraction) can be done with Amazon Comprehend, then pass results to custom model.

## Data Cleaning Best Practices

- Remove stop words before feature extraction or model training
- Retain rare words if domain experts confirm their relevance
- Assign zero scores to stop words in frequency tables

## Integration Steps

1. **Preprocess text**: Remove stop words, extract features (TF-IDF, key phrases)
2. **Store processed data**: Replace or augment raw data in S3
3. **Model training/evaluation**: Use SageMaker with built-in or custom algorithms
4. **Deploy and serve**: Use SageMaker endpoints or Deep Learning Containers

### Key Parameters
- `stop_words='english'` in `CountVectorizer`/`TfidfVectorizer`
- S3 bucket paths for raw and processed data
- Container image URI for custom MXNet models in SageMaker

## Use Cases from Questions
- Tag recommendation from blog posts: Remove stop words, use NTM for topic modeling
- Article search tool: Use TF-IDF for relevance, filter stop words
- NLP pipeline: Use Comprehend for preprocessing, SageMaker for custom classification

## Exam-Critical Points

### Service Selection Decision Tree
- **Text Preprocessing (stop words, POS tagging, key phrase extraction)**: Use Amazon Comprehend for managed NLP tasks
- **Custom Model Deployment (e.g., MXNet)**: Use AWS Deep Learning Containers with SageMaker
- **Feature Extraction for Search/Relevance**: Use TF-IDF, not LDA or word embeddings for word importance

### Common Misconceptions
- **Amazon Comprehend** does **not** support bring-your-own-model for classification; it only allows training with your data, not custom code
- **LDA** is for topic modeling, not for word-level relevance or search
- **Object Detection** algorithms are for images, not text data
- **PCA** is for dimensionality reduction, not for stop word removal or text feature extraction

### Technical Gotchas
- Always remove stop words before vectorization or topic modeling to avoid irrelevant tags or features
- TF-IDF highlights words that are frequent in a document but rare in the corpus—ideal for search and relevance
- Assign zero scores to stop words in frequency tables to exclude them from search results

### Patterns for Exam Scenarios
- If the requirement is to remove stop words: Use `CountVectorizer` or `TfidfVectorizer` with `stop_words` parameter
- If the requirement is to deploy a custom model: Use Deep Learning Containers on SageMaker, not Comprehend
- If the requirement is to rank documents by word importance: Use TF-IDF, not LDA or raw term frequency

### Must-Know Facts
- **CountVectorizer** and **TfidfVectorizer** from scikit-learn are standard for stop word removal and feature extraction
- **Amazon Comprehend** is best for managed NLP tasks, not custom model hosting
- **SageMaker** supports both built-in algorithms and custom models via containers
- **TF-IDF** is the industry standard for document search and relevance

## Implementation Examples

### Stop Word Removal
```python
from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer(stop_words='english')
X = vectorizer.fit_transform(corpus)
# Save X or vectorizer.vocabulary_ to S3 for downstream use
```

### TF-IDF
```python
from sklearn.feature_extraction.text import TfidfVectorizer
vectorizer = TfidfVectorizer(stop_words='english')
X = vectorizer.fit_transform(corpus)
# Use X to rank articles by relevance to query terms
```

### SageMaker Custom Model Configuration
```python
# Use Deep Learning Container for MXNet
estimator = MXNet(entry_point='train.py',
                  role=role,
                  instance_count=1,
                  instance_type='ml.p2.xlarge',
                  framework_version='1.6.0',
                  py_version='py3',
                  image_uri='763104351884.dkr.ecr.us-west-2.amazonaws.com/mxnet-training:1.6.0-cpu-py3')
estimator.fit({'train': s3_input_train})
```

## Exam Tip
Always match the solution to the explicit requirements (e.g., custom model, stop word removal, relevance ranking) and select the AWS service or algorithm that directly supports that use case.

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.