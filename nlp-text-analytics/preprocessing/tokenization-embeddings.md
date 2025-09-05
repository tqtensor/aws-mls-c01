# Tokenization & Embeddings

## Text Preprocessing for Embeddings

### Preprocessing Pipeline for Word2Vec and BlazingText
- **Normalization**: Always convert text to lowercase to ensure consistent word representation (e.g., "The" vs "the")
- **Tokenization**: Split sentences into individual words (tokens) before feeding into embedding algorithms
- **Stop Words Removal**: Use an English stopword dictionary to remove common words that add little semantic value (e.g., "the", "and")

### Example Preprocessing Pipeline
```python
import nltk
from nltk.corpus import stopwords
sentence = "The quck BROWN FOX jumps over the lazy dog."
sentence = sentence.lower()
tokens = nltk.word_tokenize(sentence)
tokens = [word for word in tokens if word not in stopwords.words('english')]
```

**Note**: Typo correction is not always performed in repeatable pipelines; focus on normalization and tokenization.

## AWS Services for NLP Feature Extraction

### Amazon SageMaker BlazingText
Implements Word2Vec (CBOW, Skip-gram, Batch Skip-gram) for word embeddings.

#### Modes
- **Skip-gram**: Captures context for rare words; good for semantic similarity
- **CBOW**: Faster, works well for frequent words
- **Batch Skip-gram**: Used for large-scale training

#### Configuration Example
```json
{
  "mode": "skipgram",
  "epochs": 5,
  "min_count": 5,
  "vector_dim": 100
}
```

### Amazon SageMaker Object2Vec
Learns embeddings for pairs of objects (sentences, QA pairs, products).
- Suitable for capturing relationships and context between objects, not just words
- Use for sentence-level or QA embeddings

### Amazon SageMaker seq2seq
Sequence-to-sequence models for tasks like translation, summarization, or QA embedding.
- Captures sequential dependencies and context

### Amazon Comprehend
Managed NLP service for part-of-speech tagging, key phrase extraction, entity recognition, sentiment analysis.
- Use for preprocessing tasks, not for custom model training

#### API Example
```python
import boto3
client = boto3.client('comprehend')
response = client.detect_key_phrases(Text="...", LanguageCode='en')
```

## Pre-trained Word Embeddings

Download embeddings (Word2Vec, GloVe, FastText) trained on large corpora for semantic similarity tasks.
- Use for nearest neighbor models to find words in similar contexts
- Example: Load GloVe vectors for similarity search

## Custom Classification with AWS

Use AWS Deep Learning Containers with SageMaker to deploy custom models (e.g., Apache MXNet).
- Preprocess text with Comprehend, then pass to custom classifier in SageMaker

## Feature Extraction for Downstream ML

Embedding vectors provide dense, context-aware features for ML models.
- Ensure embeddings capture both word meaning and sequence (for QA, use seq2seq or Object2Vec)

## Choosing the Right AWS Service

- **For word-level embeddings**: BlazingText (Word2Vec)
- **For sentence/QA embeddings**: Object2Vec or seq2seq
- **For preprocessing (POS tagging, key phrase extraction)**: Comprehend
- **For custom ML models**: SageMaker with Deep Learning Containers

## Nearest Neighbor Search with Embeddings

Use embedding vectors as input to nearest neighbor algorithms (e.g., FAISS, Annoy) for similarity search.

## Integration Example

Preprocess with Comprehend → Extract embeddings with BlazingText/Object2Vec → Train custom classifier in SageMaker.

## Exam-Critical Points

### Key Differentiators
- **BlazingText vs Object2Vec**: BlazingText is for word embeddings; Object2Vec is for general object (sentence, QA pair) embeddings
- **Comprehend vs SageMaker**: Comprehend is for managed NLP tasks; SageMaker is for custom ML model training and deployment
- **Pre-trained Embeddings vs One-hot Encoding**: Pre-trained embeddings capture semantic/contextual similarity; one-hot encoding does not

### Common Misconceptions & Gotchas
- **Comprehend Custom Classification**: You cannot bring your own model; you only train with your data using their algorithm
- **Typo Correction**: Not a standard repeatable preprocessing step for embeddings; focus on normalization and tokenization
- **One-hot Encoding**: Not suitable for semantic similarity or nearest neighbor search; use embeddings instead
- **BlazingText Modes**: CBOW and Skip-gram are for word-level context; not for sentence or QA pair embeddings

### Decision Patterns for Exam Scenarios
- **If custom classifier is already built (e.g., MXNet)**: Use Comprehend for preprocessing, SageMaker for deployment
- **If you need semantic similarity for words**: Use pre-trained embeddings
- **If you need embeddings for sentences or QA pairs**: Use Object2Vec or seq2seq
- **If asked for fastest solution with existing custom model**: Use managed preprocessing (Comprehend) + SageMaker containers

### Must-Know Technical Details
- **BlazingText Parameters**: `mode`, `epochs`, `min_count`, `vector_dim`
- **Object2Vec Input**: Pairs of objects (e.g., question and answer)
- **Comprehend API**: `detect_key_phrases`, `detect_entities`, `detect_sentiment`
- **SageMaker Deep Learning Containers**: Support for TensorFlow, PyTorch, MXNet
- **Nearest Neighbor Search**: Use embedding vectors, not one-hot or edit distance

## Implementation Steps for Embedding Extraction

1. Normalize and tokenize text
2. Remove stop words
3. Choose embedding algorithm (BlazingText for words, Object2Vec/seq2seq for sentences)
4. Train or download embeddings
5. Use embeddings as features for ML models or similarity search

### Exam Patterns
- If the question mentions "similar context" or "semantic similarity," always prefer embeddings over one-hot or edit distance
- If the question mentions "custom classifier already trained," do not use managed classification services

## AWS Service Selection Table

| Task                        | Service/Algorithm                | Notes                                      |
|-----------------------------|----------------------------------|--------------------------------------------|
| POS Tagging, Key Phrase     | Amazon Comprehend                | Managed, fast, API-based                   |
| Word Embeddings             | SageMaker BlazingText (Word2Vec) | CBOW/Skip-gram modes                       |
| Sentence/QA Embeddings      | SageMaker Object2Vec, seq2seq    | For context and sequence                   |
| Custom Model Deployment     | SageMaker + Deep Learning Container | Use for custom frameworks (MXNet, etc.) |
| Semantic Similarity Search  | Pre-trained Embeddings + NN      | Use FAISS, Annoy, etc.                     |

## Implementation Examples

### SageMaker BlazingText
```python
from sagemaker import get_execution_role
from sagemaker.amazon.amazon_estimator import get_image_uri
import sagemaker

role = get_execution_role()
container = get_image_uri(boto3.Session().region_name, 'blazingtext')

bt_model = sagemaker.estimator.Estimator(
    container,
    role,
    train_instance_count=1,
    train_instance_type='ml.c4.2xlarge',
    output_path='s3://your-bucket/output',
    sagemaker_session=sagemaker.Session()
)
bt_model.set_hyperparameters(mode='skipgram', epochs=5, min_count=5, vector_dim=100)
```

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.