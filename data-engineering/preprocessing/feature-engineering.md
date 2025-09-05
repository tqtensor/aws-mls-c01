# Feature Engineering & Scaling

## Feature Scaling Techniques

### Normalization vs. Standardization
- **Normalization** typically rescales features to a [0, 1] range (MinMaxScaler in sklearn)
- **Standardization** (Z-score scaling) transforms features to have mean 0 and variance 1 (StandardScaler in sklearn)
- For models sensitive to feature magnitude (e.g., linear regression, neural networks), always apply normalization or standardization to prevent features with larger scales from dominating

## Dimensionality Reduction

### PCA & Autoencoders
- Use **Principal Component Analysis (PCA)** or **autoencoders** to reduce thousands of correlated features into a smaller set of uncorrelated components, speeding up training and reducing overfitting
- PCA is available in SageMaker via built-in algorithms or sklearn in notebook instances
- PCA preserves as much variance as possible; autoencoders learn compressed representations via neural networks

## Categorical Feature Encoding

- For categorical variables (e.g., `Wall_Color`), use **one-hot encoding** (creates a binary column for each category) or **frequency encoding** (replace category with its frequency in the training set)
- Avoid integer encoding for nominal categories, as it introduces false ordinal relationships
- For color or similar features, one-hot encoding is preferred for regression models requiring numerical input

## Text Feature Engineering for NLP

- Use **stemming** (reducing words to their root form) to normalize vocabulary
- Use **TF-IDF (Term Frequency-Inverse Document Frequency)** to convert text to numerical features reflecting word importance
- These steps are essential before visualization (charts, word clouds) and model training

## Handling Skewed & Non-linear Relationships

- For skewed, non-linear numerical features (e.g., `duration` in sales data), apply **quantile binning** (discretization into bins based on quantiles) to linearize relationships and reduce skewness
- Quantile binning is available in SageMaker Data Wrangler and sklearn (`KBinsDiscretizer`)

## Feature Importance Analysis in SageMaker

- Use **SageMaker Data Wrangler**'s **Quick Model** to compute **Gini importance scores** for each feature with minimal code
- Gini importance is derived from tree-based models and indicates each feature's contribution to prediction accuracy
- Data Wrangler provides a visual, no-code interface for feature importance and multicollinearity analysis

## Multicollinearity Detection

- Use Data Wrangler's **multicollinearity measurement** and **PCA** to detect and address highly correlated features
- High multicollinearity can inflate variance and reduce model interpretability

## SageMaker Data Wrangler Key Features

- Visual data preparation, feature engineering, and analysis (including feature importance, multicollinearity, and bias reports)
- Integrates with SageMaker Studio for end-to-end ML workflows
- Supports exporting data flows as code for reproducibility

## Implementation Steps for Feature Engineering in AWS

1. Import data into SageMaker Studio/Data Wrangler
2. Perform exploratory data analysis (EDA) and visualize distributions
3. Apply scaling (normalization/standardization) as needed
4. Encode categorical variables (one-hot, frequency)
5. Reduce dimensionality (PCA/autoencoder) for high-dimensional data
6. Analyze feature importance (Gini, Quick Model)
7. Address multicollinearity and skewness (quantile binning, PCA)
8. Export processed data for model training

## Common Use Cases

- **Credit scoring**: Use PCA/autoencoders for dimensionality reduction
- **Regression with categorical features**: One-hot/frequency encoding
- **NLP**: Stemming and TF-IDF for text preprocessing
- **Sales prediction with skewed features**: Quantile binning

## Key Exam Points

### Scaling Method Selection
- **Normalization** rescales to [0, 1]; **Standardization** to mean 0, variance 1
- Both reduce the dominance of high-magnitude features, but standardization is often preferred for algorithms assuming Gaussian distributions

### When to Use Dimensionality Reduction
- Use when you have thousands of features, high correlation, slow training, or overfitting
- PCA/autoencoders create new, uncorrelated features, preserving most information
- Removing correlated features manually is impractical for large datasets

### Categorical Encoding Best Practices
- Never use arbitrary integer mapping for nominal categories (e.g., Red=1, Green=10), as it introduces false order
- One-hot encoding is the default for ML models needing numerical input

### Text Processing Requirements
- Stemming reduces vocabulary size; TF-IDF highlights important words
- Named entity recognition and sentiment analysis are downstream tasks, not preprocessing steps

### Quantile Binning Applications
- Use for skewed, non-linear numerical features in regression
- Transforms continuous variables into categorical bins, helping linear models capture non-linear relationships

### Feature Importance Analysis
- Gini importance is fast, visual, and requires no code in Data Wrangler
- PCA and SVD do not provide feature importance scores; they reduce dimensionality

### Common Mistakes
- Normalization does not always mean mean=0, variance=1 (that's standardization)
- Quantile binning transforms numerical to categorical; may lose some ordinal information
- TF-IDF is for feature extraction, not visualization; word clouds typically use raw frequency
- PCA/autoencoders do lose some information, but preserve most variance

### Decision Guidelines
- If the problem is high feature magnitude: Normalize/standardize
- If too many correlated features: PCA/autoencoder
- If categorical variable in regression: One-hot/frequency encoding
- If text data for EDA/NLP: Stemming + TF-IDF
- If skewed, non-linear feature: Quantile binning
- If feature importance needed with least effort: Data Wrangler Quick Model (Gini importance)

## Code Examples

### Standardization (sklearn)
```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

### One-hot Encoding (pandas)
```python
X = pd.get_dummies(X, columns=['Wall_Color'])
```

### PCA (sklearn)
```python
from sklearn.decomposition import PCA
pca = PCA(n_components=10)
X_pca = pca.fit_transform(X)
```

### TF-IDF (sklearn)
```python
from sklearn.feature_extraction.text import TfidfVectorizer
tfidf = TfidfVectorizer()
X_tfidf = tfidf.fit_transform(text_data)
```

### Quantile Binning (sklearn)
```python
from sklearn.preprocessing import KBinsDiscretizer
kb = KBinsDiscretizer(n_bins=5, encode='ordinal', strategy='quantile')
X_binned = kb.fit_transform(X[['duration']])
```

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.