# Missing Data & Imputation

## AWS Services for Data Imputation

### Amazon SageMaker Data Wrangler
- Used for importing, cleaning, imputing, and transforming data from Amazon S3
- Supports time series resampling, missing value imputation, and seasonal trend decomposition
- Provides "Impute missing values" transform with advanced options including **Multiple Imputation (MICE)**

### Amazon SageMaker Autopilot
- Automates ML workflows, but for imputation and preprocessing, Data Wrangler is preferred for granular control

### Amazon S3
- Common storage for raw datasets; Data Wrangler can directly import data from S3 for preprocessing

## Imputation Techniques

### Mean/Median Imputation
- Replace missing or anomalous values (e.g., age=0 for patients >65) with the mean or median of the feature
- Use median to reduce bias from outliers
- Suitable for random, small-scale missingness (<10% of data)

```python
df['age'] = df['age'].replace(0, df['age'].median())
```

### Linear Interpolation
- For time series (e.g., daily sales), interpolate missing values using adjacent data points
- Suitable for continuous time series data; not for categorical or non-sequential data

```python
df['sales'] = df['sales'].interpolate(method='linear')
```

### Multiple Imputation (MICE)
- Use relationships between columns to impute missing values, especially when a large portion (e.g., 30%) is missing
- Preserves dataset integrity and leverages inter-feature relationships
- Iteratively models each variable with missing values as a function of other variables
- AWS implementation: Use Data Wrangler's "Impute missing values" transform with advanced options

## Resampling & Aggregation

### Time Series Resampling
- Aggregate hourly data to daily totals to handle missing hourly values and prepare for daily forecasting
- Use Data Wrangler's "Resample Time Series" transform to aggregate and fill missing intervals

```python
df_daily = df.resample('D').sum()
```

### Seasonal Trend Decomposition
- Use Data Wrangler to decompose time series into trend, seasonality, and residuals to assess ARIMA suitability
- Available in Data Wrangler for time series analysis before ARIMA modeling

## Handling Data Anomalies

### Identify and Correct Invalid Entries
- E.g., age=0 for elderly patients is an anomaly; correct via imputation rather than deletion to preserve data volume
- Always prefer imputation over deletion to maintain sample size and feature richness

### Avoid Dropping Features/Records
- Dropping critical features (like age) or large portions of data (e.g., 10%) is discouraged unless absolutely necessary
- Listwise deletion removes entire rows with missing data—leads to significant data loss and is rarely preferred

## Best Practices

### Data Integrity
- Always prefer imputation over deletion to maintain sample size and feature richness
- Leverage feature relationships using correlated columns for imputation when possible (multiple imputation)
- Validate imputed values to ensure they are realistic and do not introduce bias

### Configuration Parameters
- If >10% of a feature is missing, prefer advanced imputation (multiple imputation) over simple mean/median
- For missing days/hours in time series, use interpolation or resampling before modeling

## Common Use Cases

- **Healthcare Predictive Modeling**: Impute missing patient ages using mean/median to retain age as a critical predictor
- **Retail Sales Forecasting**: Impute missing daily sales using linear interpolation for time series models
- **E-commerce Data Reconstruction**: Use multiple imputation when a column has substantial missing data and other columns can help reconstruct it

## Key Exam Points

### Imputation Method Selection
- **Mean/Median vs. Multiple Imputation**: Mean/median is for random, small-scale missingness; multiple imputation is for larger, systematic gaps and leverages inter-feature relationships
- **Listwise Deletion**: Removes entire rows with missing data—leads to significant data loss and is rarely preferred
- **Last Observation Carried Forward**: Only suitable for time series with sequential dependency; not for reconstructing missing values from other features

### Decision Guidelines
- **If a critical feature has anomalous values** (e.g., age=0 for elderly patients): Impute with mean/median, not drop
- **If a column is missing a large portion and other columns are correlated**: Use multiple imputation
- **For time series with missing intervals**: Use linear interpolation or resample to aggregate data
- **For ARIMA suitability**: Aggregate to the required frequency (daily), perform seasonal decomposition, and ensure no missing values

### Technical Specifications
- **Linear Interpolation**: Suitable for continuous time series data; not for categorical or non-sequential data
- **Multiple Imputation (MICE)**: Iteratively models each variable with missing values as a function of other variables
- **Mean/Median Imputation**: Use median for skewed distributions; mean for symmetric distributions

### Thresholds
- **<10% missing**: Mean/median imputation is acceptable
- **>10% missing**: Consider multiple imputation or advanced techniques

### AWS Technical Details
- **Data Wrangler Imputation**: Supports mean, median, mode, and advanced imputation (MICE). Accessible via UI or Python SDK
- **Resampling in Data Wrangler**: Use "Resample Time Series" transform to aggregate and fill missing intervals
- **Seasonal Trend Decomposition**: Available in Data Wrangler for time series analysis before ARIMA modeling
- **Autopilot Limitations**: Autopilot automates model selection but does not provide granular control over imputation steps

### Common Mistakes
- **K-Means for Imputation**: K-means is for clustering, not for imputing missing values. KNN (not present in options) is sometimes used for imputation
- **Dropping Features/Records**: Avoid unless the feature is non-predictive or the missingness is minimal
- **Mean Substitution Bias**: Using mean/median for large missing portions (>10-30%) can introduce bias and reduce variance

### Exam Patterns
- **If missing data is highlighted as a performance issue**: Imputation is the first corrective step
- **If the question mentions leveraging other columns for reconstruction**: Multiple imputation is preferred
- **If time series data is missing intervals**: Interpolation or resampling is required before modeling

## Code Examples

### Data Wrangler Imputation
```python
import awswrangler as wr
df = wr.s3.read_csv('s3://bucket/data.csv')
df['feature'] = df['feature'].fillna(df['feature'].median())
```

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.