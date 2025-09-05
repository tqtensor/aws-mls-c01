# Collaborative Filtering and User Analytics

## Core Knowledge and Implementation Details

- **Collaborative Filtering Overview**
  - Predicts user preferences by analyzing similarities between users or items based on historical interactions (e.g., purchases, clicks, ratings).
  - Two main types: User-based (find similar users) and Item-based (find similar items).

- **AWS Services for Recommendation Systems**
  - **Amazon Personalize**: Managed service for building, training, and deploying personalized recommendation models with minimal development effort.
    - Recipes: `USER_PERSONALIZATION` (general recommendations), `PERSONALIZED_RANKING` (re-rank a list of items for a user).
    - Supports real-time filtering (e.g., exclude previously purchased items).
    - APIs: `GetRecommendations`, `GetPersonalizedRanking`.
  - **Amazon SageMaker**: For custom ML models, including collaborative filtering (e.g., Factorization Machines, Neural Collaborative Filtering).
    - Requires more development effort (data prep, model training, endpoint hosting).
  - **Amazon EMR + Apache Spark MLlib**: Scalable distributed training for collaborative filtering (e.g., ALS algorithm).

- **Implementation Steps for Amazon Personalize**
  1. Prepare datasets: Interactions (user-item events), Items, Users.
  2. Select recipe (`USER_PERSONALIZATION` for general recommendations).
  3. Train solution version.
  4. Create campaign for real-time inference.
  5. Use filters to exclude items (e.g., previously purchased).
  6. Integrate with web app via API calls (`GetRecommendations`).

- **Implementation Steps for Spark MLlib on EMR**
  1. Ingest user-item interaction data into EMR cluster.
  2. Use Spark MLlib’s ALS (Alternating Least Squares) for collaborative filtering.
  3. Train model, tune hyperparameters (e.g., rank, regularization).
  4. Deploy model for batch or real-time inference.

- **Periodic Model Retraining**
  - Models must be retrained regularly with new data to handle concept drift (changes in user behavior, product inventory).
  - Use both original and new data for retraining to maintain historical context and adapt to recent trends.

- **Filtering Recommendations**
  - Always exclude items the user has already purchased to improve relevance.
  - Amazon Personalize supports real-time filtering via filter expressions.

- **Use Case Scenarios**
  - **Sales Improvement**: Use collaborative filtering to recommend products based on user similarity.
  - **Customer Analytics**: Use collaborative filtering for identifying shopping patterns and trends.
  - **Performance Degradation**: Retrain models with new data to restore recommendation effectiveness.
  - **Rapid Deployment**: Use Amazon Personalize for fastest time-to-market with minimal coding.

- **Technical Specifications**
  - **Amazon Personalize**: Supports real-time, batch, and event-based recommendations.
  - **Spark MLlib ALS**: Key parameters—`rank` (latent factors), `maxIter` (iterations), `regParam` (regularization).
  - **SageMaker**: Use GPU instances for deep learning models (e.g., Neural Collaborative Filtering).

- **Code Example: Amazon Personalize API Call**
  ```python
  import boto3
  personalize_runtime = boto3.client('personalize-runtime')
  response = personalize_runtime.get_recommendations(
      campaignArn='arn:aws:personalize:region:account-id:campaign/campaign-name',
      userId='USER_ID',
      filterArn='arn:aws:personalize:region:account-id:filter/filter-name'
  )
  recommendations = response['itemList']
  ```

## Exam-Critical Points

- **Collaborative Filtering vs. Content-Based Filtering**
  - Collaborative filtering: Based on user/user or item/item similarities.
  - Content-based filtering: Based on item attributes and user’s past interactions with similar items.
  - For user similarity and behavior-based recommendations, collaborative filtering is preferred.

- **Amazon Personalize vs. SageMaker/EMR**
  - **Amazon Personalize**: Easiest, fastest, managed, supports filtering and real-time recommendations.
  - **SageMaker/EMR**: More flexible, customizable, but requires more development and infrastructure management.

- **Recipe Selection in Amazon Personalize**
  - `USER_PERSONALIZATION`: For general recommendations based on user history.
  - `PERSONALIZED_RANKING`: For re-ranking a provided list of items for a user.
  - Choose `USER_PERSONALIZATION` for most user-centric recommendation scenarios.

- **Common Misconceptions**
  - LDA (Latent Dirichlet Allocation): Used for topic modeling, not for collaborative filtering or recommendations.
  - Random Cut Forest (RCF): Used for anomaly detection, not for user analytics or recommendations.
  - Neural Networks: Generic term; for recommendations, use specialized architectures (e.g., Neural Collaborative Filtering).
  - Improving website speed (EC2, GPU): Does not improve recommendation relevance.

- **Model Maintenance**
  - Periodic retraining with new data is essential to prevent concept/data drift.
  - Hyperparameter tuning alone does not address drift caused by changing user behavior or inventory.

- **Filtering Out Purchased Items**
  - Always implement logic or use built-in filters to exclude items already purchased by the user.
  - In Amazon Personalize, use filter expressions in API calls.

- **Decision Tree for Service Selection**
  - Need rapid deployment and minimal coding? → **Amazon Personalize**
  - Need custom model or algorithm? → **SageMaker** or **EMR + Spark MLlib**
  - Need to filter recommendations? → Use Amazon Personalize filters or post-process results.

- **Best Practices**
  - Use managed services (Amazon Personalize) for production-grade, scalable, and maintainable recommendation systems.
  - Regularly update models with new user and item data.
  - Monitor model performance for signs of drift and retrain as needed.

- **Exam Patterns**
  - If scenario mentions user similarity, behavior, or preferences → Collaborative Filtering.
  - If scenario asks for fastest/least effort solution → Amazon Personalize.
  - If scenario mentions performance degradation over time → Retrain with new data.
  - If scenario mentions filtering out purchased items → Use Amazon Personalize filters.

- **Must-Know AWS API Operations**
  - `GetRecommendations` (USER_PERSONALIZATION)
  - `GetPersonalizedRanking` (PERSONALIZED_RANKING)
  - Campaign creation and filter configuration in Amazon Personalize.

## References

- [Amazon Personalize Documentation](https://docs.aws.amazon.com/personalize/latest/dg/what-is-personalize.html)
- [AWS Blog: Building a Recommendation Engine with Spark ML on Amazon EMR](https://aws.amazon.com/blogs/big-data/building-a-recommendation-engine-with-spark-ml-on-amazon-emr-using-zeppelin/)
- [Amazon SageMaker Factorization Machines](https://docs.aws.amazon.com/sagemaker/latest/dg/fact-machines.html)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.