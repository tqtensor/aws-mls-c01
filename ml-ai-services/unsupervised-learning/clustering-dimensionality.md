# Clustering & Dimensionality Reduction

## Core Knowledge & Implementation Details

- **AWS Services for Clustering & Dimensionality Reduction**
  - **Amazon SageMaker**: Provides built-in algorithms for k-means clustering, PCA, and t-SNE. Supports large-scale, distributed training and inference.
  - **Amazon SageMaker K-Means**: Unsupervised clustering algorithm; scalable for large datasets; supports input in CSV or RecordIO protobuf format.
  - **Amazon SageMaker PCA**: Dimensionality reduction algorithm; can preprocess high-dimensional data before clustering; supports both batch transform and real-time inference.

- **Step-by-Step Implementation Approach**
  1. **Data Preparation**: Clean and preprocess data (handle missing values, normalize features).
  2. **Dimensionality Reduction**: Apply PCA to reduce the number of variables (especially when dataset has hundreds of columns).
     - Example: `from sagemaker import PCA`
     - Configure `num_components` parameter to select number of principal components.
  3. **Clustering**: Use k-means on the reduced dataset to segment data into groups.
     - Example: `from sagemaker import KMeans`
     - Set `k` parameter for number of clusters.
  4. **Visualization**: Use t-SNE for visualizing high-dimensional data in 2D scatter plots.
     - Example: `from sagemaker import TSNE`
     - Configure `perplexity` and `learning_rate` parameters.

- **Choosing Algorithms**
  - **PCA**: Use when dataset has a large number of numeric variables; reduces dimensionality, improves model accuracy, and decreases processing time.
  - **K-Means**: Use for segmenting data into subgroups based on shared characteristics; works best after dimensionality reduction.
  - **t-SNE**: Use for visualizing natural groupings in high-dimensional data; not for clustering, but for exploratory data analysis.
  - **LDA**: Only for topic modeling on text data, not for numeric/categorical clustering.
  - **Factorization Machines (FM)**: For supervised learning on sparse data (e.g., recommendations), not for clustering.
  - **MCA**: For categorical data only; not suitable for numeric-only datasets.

- **Important Parameters & Configurations**
  - **K-Means**: `k` (number of clusters), `init_method` (random/plus-plus), `max_iter`, `tol` (tolerance for convergence).
  - **PCA**: `num_components` (number of principal components), `algorithm_mode` (randomized/regular).
  - **t-SNE**: `perplexity` (typically 5-50), `learning_rate`, `n_iter` (number of iterations).

- **Determining Optimal Number of Clusters (k)**
  - Use the **Elbow Method**: Run k-means for a range of k values, plot Sum of Squared Errors (SSE) vs. k, and select k at the "elbow" point where SSE reduction slows.
    - Example code:
      ```python
      sse = []
      for k in range(1, 10):
          kmeans = KMeans(n_clusters=k).fit(X)
          sse.append(kmeans.inertia_)
      plt.plot(range(1, 10), sse)
      plt.xlabel('k')
      plt.ylabel('SSE')
      plt.show()
      ```

- **Common Use Cases**
  - **Census Data Analysis**: Use PCA to reduce hundreds of survey questions to key components, then k-means to cluster respondents by province/city.
  - **Customer Segmentation**: For marketing, use PCA to reduce variables, then k-means to identify customer groups likely to respond to campaigns.
  - **Shopping Habits Analysis**: Use t-SNE to visualize natural groupings in customer behavior data.

- **Best Practices**
  - Always apply dimensionality reduction (PCA) before clustering when dealing with high-dimensional numeric data.
  - Normalize/standardize features before PCA or k-means to ensure fair distance calculations.
  - Use t-SNE only for visualization, not for clustering or determining k.

- **Technical Specifications**
  - **SageMaker K-Means**: Supports up to 1000 clusters, can process millions of records.
  - **SageMaker PCA**: Can handle thousands of features; outputs transformed data for downstream tasks.
  - **SageMaker t-SNE**: Suitable for datasets up to ~10,000 samples due to computational cost.

- **Code Example: SageMaker K-Means & PCA Pipeline**
  ```python
  from sagemaker import PCA, KMeans
  # PCA
  pca = PCA(role='SageMakerRole', instance_count=1, instance_type='ml.m4.xlarge', num_components=10)
  pca.fit('s3://bucket/input-data')
  # K-Means
  kmeans = KMeans(role='SageMakerRole', instance_count=1, instance_type='ml.m4.xlarge', k=5)
  kmeans.fit('s3://bucket/pca-output')
  ```

## Exam-Critical Points

- **Key Differentiators**
  - **PCA vs. MCA**: PCA for numeric data; MCA for categorical data.
  - **K-Means vs. t-SNE**: K-means for clustering; t-SNE for visualization only.
  - **LDA**: Only for topic modeling on text, not for clustering numeric/categorical data.
  - **FM**: Supervised learning for sparse data, not for unsupervised clustering.

- **Common Misconceptions & Gotchas**
  - **Elbow Plot**: Used to determine optimal k in k-means, not for visualizing clusters.
  - **t-SNE**: Does not determine number of clusters; only visualizes data structure.
  - **K-Means with High-Dimensional Data**: Suffers from curse of dimensionality; always use PCA first.
  - **Scatter Plot of PCA Components**: Good for visualizing clusters, but not for determining optimal k.
  - **Box Plots/Line Graphs**: Not suitable for visualizing clusters or determining k.

- **Decision Patterns for Exam Scenarios**
  - **High Number of Numeric Variables**: Apply PCA, then k-means.
  - **Need to Visualize Groupings Quickly**: Use t-SNE with scatter plot.
  - **Need to Determine Optimal k**: Use elbow method (SSE vs. k plot).
  - **Text Data Analysis**: Use LDA, not PCA/k-means.
  - **Sparse Data for Recommendations**: Use FM, not PCA/k-means.

- **Must-Know Technical Details**
  - **PCA Reduces Processing Time & Increases Accuracy**: By removing redundant/noisy features.
  - **K-Means Requires Numeric Input**: Categorical data must be encoded.
  - **t-SNE Parameters**: Perplexity affects cluster separation; too high/low can distort visualization.
  - **SSE in Elbow Method**: Measures within-cluster variance; optimal k is where SSE reduction plateaus.
  - **SageMaker Algorithm Inputs**: CSV or RecordIO for k-means/PCA; ensure correct format.

- **AWS Configuration Tips**
  - Use `ml.m4.xlarge` or larger instances for high-dimensional data.
  - Store input/output data in S3 buckets for SageMaker jobs.
  - Use batch transform for large datasets; real-time inference for small/interactive tasks.

- **Exam Patterns**
  - If scenario mentions "large number of variables" and "low accuracy/high latency", answer is PCA.
  - If scenario asks for "segmenting customers/groups", answer is k-means (possibly after PCA).
  - If scenario asks for "visualizing groupings", answer is t-SNE with scatter plot.
  - If scenario asks for "optimal number of clusters", answer is elbow method (SSE vs. k plot).

- **Technical Thresholds**
  - **PCA**: Choose number of components to retain >90% variance.
  - **K-Means**: Test k in range 2-10 for elbow method.
  - **t-SNE**: Use perplexity 30-50 for most datasets.

- **Sample SageMaker Configuration for Clustering**
  ```python
  from sagemaker import KMeans
  kmeans = KMeans(role='SageMakerRole', instance_count=1, instance_type='ml.m4.xlarge', k=5)
  kmeans.fit('s3://bucket/pca-output')
  ```

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.