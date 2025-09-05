# Data Encoding & Transformation

## Similarity Encoding for Categorical Variables

- Use similarity encoding to transform categorical variables (e.g., country codes) into numeric variables with minimal increase in dimensionality and no information loss
- Unlike one-hot encoding, similarity encoding creates dense numeric representations based on string similarity, reducing feature space size
- In AWS, implement similarity encoding using custom Python scripts in SageMaker Processing or Data Wrangler custom transforms

## One-Hot Encoding for Multi-Select Survey Data

- For datasets where respondents can select multiple options (multi-label), apply one-hot encoding to each possible option per question
- In SageMaker Data Wrangler, use the "Encode Categorical" transform and select "One-hot encoding" for each categorical column
- This ensures each response is fully represented for models like logistic regression

## Principal Component Analysis (PCA) for Feature Space Variance

- Use PCA in SageMaker Data Wrangler to analyze variance along different directions in the feature space and reduce dimensionality
- PCA helps identify the most informative combinations of features, especially when predictors are correlated
- In Data Wrangler, add a "Dimensionality Reduction" step and select PCA, configuring the number of components as needed

## Multicollinearity Detection with VIF

- Use Data Wrangler's multicollinearity measurement features, such as **Variance Inflation Factor (VIF)**, to detect highly correlated predictors
- High VIF values indicate redundancy among features, which can degrade model performance

## Hyperparameter Scaling in SageMaker Tuning

- For hyperparameters sensitive near the upper end of a range (e.g., 0.5 < x < 1.0, optimal near 1.0), use **Reverse Logarithmic Scaling** in SageMaker hyperparameter tuning jobs
- This scaling focuses search efforts near the higher end, increasing efficiency and consistency
- In SageMaker, set the `ScalingType` parameter to `ReverseLogarithmic` in the hyperparameter tuning configuration

## Data Wrangler Data Quality and Insights

- Use Data Wrangler's **Data Quality and Insights Report** to visualize feature distributions, missing values, and feature importance
- While useful for overall data quality, this report is not a substitute for PCA or VIF when analyzing variance or multicollinearity

## Best Practices

### Mapping and Transformation
- Avoid mapping categorical variables to broader categories (e.g., country to continent) if it results in information loss
- Only add new columns (e.g., full country names) if required for interpretability, not for model training

### AWS Service Integration
- Use Amazon SageMaker Data Wrangler for data preprocessing, feature engineering, and exploratory analysis
- For custom encoding or transformations, leverage SageMaker Processing jobs with custom scripts

### Model Requirements
- Logistic regression in SageMaker expects numeric input features; categorical variables must be encoded (e.g., one-hot, similarity encoding)
- For survey data with multiple selections per question, ensure each possible option is represented as a separate binary feature

### Feature Selection and Automation
- Use Data Wrangler's feature importance and PCA to select features most predictive of the target variable
- Save Data Wrangler flows as reusable pipelines for consistent preprocessing across training and inference

## Key Exam Points

### Encoding Method Selection
- **Similarity encoding** minimizes dimensionality increase and preserves all information; one-hot encoding can cause high dimensionality with many categories
- Choose similarity encoding for categorical variables with many unique values and when dimensionality is a concern
- Always use one-hot encoding for multi-label categorical data to ensure each possible selection is captured as a feature
- Binning or manual labeling (e.g., via Mechanical Turk) is not appropriate for multi-select scenarios

### Analysis Techniques
- Use **PCA** to understand variance and reduce dimensionality; use **VIF** to detect multicollinearity
- PCA transforms features into orthogonal components; VIF quantifies redundancy among original features
- Data Quality and Insights Reports are for data profiling, not for variance or multicollinearity analysis

### Hyperparameter Scaling
- **Reverse Logarithmic Scaling** is optimal when the best value is near the upper bound of the search range
- Linear scaling distributes search evenly; logarithmic scaling focuses on lower values; reverse logarithmic focuses on higher values
- SageMaker hyperparameter tuning supports different scaling types via the `ScalingType` parameter

### Decision Guidelines
- If categorical variable has few unique values: Use one-hot encoding
- If many unique values and need to minimize dimensionality: Use similarity encoding
- For multi-label data: Always use one-hot encoding per possible label

### Implementation Notes
- Do not aggregate or map categorical variables to broader categories if the model requires full granularity
- Adding columns (e.g., full country names) increases data size without adding predictive value
- Data Wrangler provides built-in transforms for encoding, PCA, and multicollinearity analysis
- SageMaker Data Wrangler supports exporting flows as Python scripts for automation

### Common Mistakes
- Don't confuse feature selection (predictive power) with feature transformation (variance, multicollinearity)
- Don't use services like Textract or Mechanical Turk for encoding or feature engineering tasks
- One-hot encoding is not always the best for categorical variables with many unique values due to dimensionality explosion

## Code Examples

### SageMaker Hyperparameter Tuning with Reverse Logarithmic Scaling
```python
from sagemaker.tuner import HyperparameterTuner, ContinuousParameter

hyperparameter_ranges = {
    'my_param': ContinuousParameter(0.5, 1.0, scaling_type='ReverseLogarithmic')
}

tuner = HyperparameterTuner(
    estimator=my_estimator,
    objective_metric_name='validation:accuracy',
    hyperparameter_ranges=hyperparameter_ranges,
    max_jobs=20,
    max_parallel_jobs=2
)
```

### One-Hot Encoding in Data Wrangler
1. Add transform: "Encode Categorical"
2. Select columns: e.g., `survey_q1_optionA`, `survey_q1_optionB`
3. Choose "One-hot encoding" as the method

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.