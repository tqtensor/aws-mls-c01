# Topic Modeling & Information Extraction

## Core Knowledge & Implementation Details

- **AWS Services for Topic Modeling & Information Extraction**
  - **Amazon SageMaker Neural Topic Model (NTM):** Unsupervised learning algorithm for discovering topics in large text corpora. Suitable for custom, scalable topic modeling.
  - **Amazon SageMaker Latent Dirichlet Allocation (LDA):** Classic unsupervised topic modeling algorithm. Requires specifying the number of topics.
  - **Amazon Comprehend:** Fully managed NLP service with built-in topic modeling (uses LDA under the hood), entity extraction, sentiment analysis, and language detection.
  - **Amazon Translate:** Managed neural machine translation service for converting text between languages, often used to normalize multilingual corpora before topic modeling.
  - **scikit-learn CountVectorizer:** Python library function for converting text to a matrix of token counts, with built-in stopword removal.

- **Text Preprocessing Best Practices**
  - **Stopword Removal:** Essential to eliminate common words (e.g., "a", "an", "the") that do not contribute to topic meaning. Use `CountVectorizer(stop_words='english')` in scikit-learn or similar preprocessing before modeling.
  - **Rare Word Handling:** Rare words may be retained if they are contextually relevant, as determined by domain experts.
  - **Data Format:** Ensure input data is in a supported format (e.g., JSON, CSV, or plain text) and stored in Amazon S3 for SageMaker or Comprehend processing.

- **Implementation Steps for Topic Modeling**
  1. **Data Collection:** Gather raw text data (e.g., blog posts, comments, audit documents) and store in Amazon S3.
  2. **Preprocessing:** Remove stopwords, tokenize, and optionally lemmatize/stem text. Use scikit-learn or NLTK for preprocessing.
  3. **Language Normalization:** For multilingual data, use Amazon Translate to convert all text to a common language (e.g., English).
  4. **Model Selection:** Choose between Amazon Comprehend (managed, easy), SageMaker NTM (deep learning, scalable), or SageMaker LDA (classic, interpretable).
  5. **Model Training:** Configure and run the chosen algorithm, specifying parameters such as the number of topics (e.g., `num_topics=10` for LDA/NTM).
  6. **Topic Extraction:** Retrieve top words per topic and assign topic distributions to documents.
  7. **Postprocessing:** Use topic-word distributions to tag or prioritize documents.

- **TF-IDF for Information Extraction**
  - **Term Frequency-Inverse Document Frequency (TF-IDF):** Highlights words that are frequent in a document but rare across the corpus, capturing word importance and relevance.
  - **Implementation:** Compute TF for each word in a document, IDF across the corpus, and multiply to get the TF-IDF score. Use scikit-learn's `TfidfVectorizer`.

- **Use Cases from Exam Scenarios**
  - **Tag Recommendation:** Use NTM/LDA after stopword removal to recommend meaningful tags for blog posts.
  - **Multilingual Topic Discovery:** Translate all comments to English with Amazon Translate, then use Comprehend or NTM for topic modeling.
  - **Document Prioritization:** Use LDA/NTM to discover topics in audit documents, then prioritize based on topic relevance (e.g., "adverse events").
  - **Search Relevance:** Use TF-IDF to rank articles by the importance of queried words, improving search tool effectiveness.

- **Configuration Examples**
  - **scikit-learn CountVectorizer for Stopword Removal:**
    ```python
    from sklearn.feature_extraction.text import CountVectorizer
    vectorizer = CountVectorizer(stop_words='english')
    X = vectorizer.fit_transform(documents)
    ```
  - **Amazon Comprehend Topic Modeling API:**
    ```python
    import boto3
    comprehend = boto3.client('comprehend')
    response = comprehend.start_topics_detection_job(
        InputDataConfig={'S3Uri': 's3://bucket/input/', 'InputFormat': 'ONE_DOC_PER_FILE'},
        OutputDataConfig={'S3Uri': 's3://bucket/output/'},
        DataAccessRoleArn='arn:aws:iam::account-id:role/ComprehendRole',
        NumberOfTopics=10
    )
    ```
  - **Amazon SageMaker NTM Estimator Example:**
    ```python
    from sagemaker import get_execution_role
    from sagemaker.amazon.amazon_estimator import get_image_uri
    import sagemaker

    ntm_image = get_image_uri(boto3.Session().region_name, 'ntm')
    ntm = sagemaker.estimator.Estimator(
        ntm_image,
        role,
        train_instance_count=1,
        train_instance_type='ml.c4.xlarge',
        output_path='s3://bucket/output/',
        sagemaker_session=sagemaker.Session()
    )
    ntm.set_hyperparameters(num_topics=10, feature_dim=1000, mini_batch_size=256)
    ```

- **Choosing Between Services**
  - **Amazon Comprehend:** Best for quick, managed topic modeling with minimal setup.
  - **SageMaker NTM/LDA:** Use for custom, large-scale, or more tunable topic modeling.
  - **Amazon Translate:** Always use for language normalization before topic modeling on multilingual data.

---

## Exam-Critical Points

- **Key Differentiators**
  - **Comprehend vs. SageMaker NTM/LDA:** Comprehend is fully managed and easy to use; NTM/LDA in SageMaker offer more control and scalability.
  - **NTM vs. LDA:** Both are for topic modeling; NTM uses neural networks (potentially better for large, complex data), LDA is probabilistic and interpretable.
  - **TF-IDF vs. Topic Modeling:** TF-IDF is for word/document relevance (information retrieval); topic modeling is for discovering abstract topics (unsupervised clustering).

- **Common Misconceptions & Gotchas**
  - **BlazingText:** Not for topic modeling; used for word embeddings and text classification.
  - **Amazon Lex:** Not for topic modeling; used for conversational interfaces (chatbots).
  - **Random Forest, SVM, Linear Regression:** These are supervised algorithms, not suitable for unsupervised topic modeling.
  - **Entity Recognition APIs:** Not used for stopword removal or topic modeling; used for extracting named entities.

- **Decision Patterns for Exam Scenarios**
  - **If you need to remove stopwords:** Use preprocessing tools like scikit-learn's `CountVectorizer` before modeling.
  - **If data is multilingual:** Always translate to a common language (Amazon Translate) before topic modeling.
  - **If you need to discover topics in unlabeled text:** Use LDA or NTM (SageMaker or Comprehend).
  - **If you need to rank documents by word importance:** Use TF-IDF, not topic modeling.

- **Must-Know Technical Details**
  - **Stopword Removal:** Always preprocess text to remove stopwords for better topic modeling results.
  - **Number of Topics:** Must be specified for LDA/NTM (e.g., `num_topics=10`).
  - **Input Data Format:** For SageMaker/Comprehend, input data must be in S3 and in supported formats.
  - **TF-IDF Calculation:** `TF = (Number of times term t appears in a document) / (Total terms in the document)`, `IDF = log_e(Total number of documents / Number of documents with term t)`.
  - **Comprehend Topic Modeling:** Uses LDA, supports up to 100 topics, and requires IAM role for S3 access.
  - **NTM/LDA Output:** Returns topic-word distributions and document-topic assignments; use top-N words per topic for interpretation.
  - **Rare Words:** Only remove if domain experts deem them irrelevant; otherwise, retain for potential topic significance.

- **Exam Scenario Patterns**
  - **Tagging/Recommendation:** Remove stopwords, use NTM/LDA for topic extraction, assign tags based on top topic words.
  - **Multilingual Analysis:** Translate all text, then apply topic modeling.
  - **Document Prioritization:** Use topic modeling to identify and prioritize documents by topic relevance.
  - **Search Tools:** Use TF-IDF to rank articles by the importance of queried words, not just frequency.

- **Sample Decision Tree**
  ```
  Is the task topic modeling?
    └─ Yes: Is the data multilingual?
          └─ Yes: Use Amazon Translate → Topic Modeling (Comprehend or NTM/LDA)
          └─ No: Use Comprehend or NTM/LDA directly
    └─ No: Is the task information retrieval (search/relevance)?
          └─ Yes: Use TF-IDF
  ```

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.