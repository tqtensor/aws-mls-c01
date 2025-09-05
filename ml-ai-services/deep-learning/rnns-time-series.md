# RNNs, Sequence Models & Time Series

## Core Knowledge & Implementation Details

- **Amazon SageMaker Linear Learner for Time Series Regression**
  - Use `predictor_type='regressor'` for forecasting continuous numeric values (e.g., air quality in ppm).
  - Suitable for prototyping with limited historical data (e.g., 1 year of daily measurements).
  - Linear Learner is easy to implement and train; serves as a strong baseline for time series forecasting.

- **Recurrent Neural Networks (RNNs) for Sequential Data**
  - RNNs are ideal for modeling time series and sequential sensor data (e.g., engine telemetry).
  - For predictive maintenance, label data with fault occurrence times to enable supervised learning.
  - RNNs can learn temporal dependencies and patterns in sequential data.

- **Seq2Seq Models in Amazon SageMaker**
  - Use SageMaker’s built-in `seq2seq` algorithm for sequence-to-sequence tasks (e.g., language translation).
  - Attention mechanism is critical for handling long input sequences; tune hyperparameters like `attention_type`, `attention_num_hidden`, and `attention_coverage_type`.
  - Without proper attention configuration, translation quality degrades for long sentences.

- **Word Embeddings for NLP Tasks**
  - Pretrain word embeddings (e.g., `word2vec`) on domain-specific corpora for maximum performance boost in text classification.
  - Initialize model input layers with pretrained embeddings to capture semantic relationships and context.
  - TF-IDF vectors are less effective for deep learning models compared to word embeddings.

- **Regularization Techniques to Prevent Overfitting**
  - Apply L1 and L2 regularization to penalize large weights and improve generalization.
  - Add dropout layers to randomly deactivate neurons during training, reducing model complexity.
  - Reduce the number of layers in deep networks to avoid excessive capacity and overfitting.

- **Hyperparameter Tuning for Deep Learning**
  - High learning rates can cause oscillating training accuracy; lower the learning rate for stable convergence.
  - Early stopping (monitoring validation loss) helps prevent overfitting and wasted computation.
  - Batch size impacts training dynamics; too large a batch size may reduce generalization.

- **AWS Service Selection for Time Series and Sequence Data**
  - Use RNNs for time series prediction and event forecasting.
  - CNNs are not suitable for time series or sequential sensor data; they are designed for spatial data (e.g., images).
  - Random Cut Forest (RCF) is for anomaly detection, not forecasting.
  - k-Nearest-Neighbors (kNN) is not designed for time series forecasting.

- **Data Preparation for Sequence Models**
  - Label sequential data for supervised learning tasks (e.g., predictive maintenance).
  - For NLP, preprocess text and align sentence pairs for translation tasks.
  - Shuffle datasets to ensure randomness, but this alone does not address overfitting.

---

## Exam-Critical Points

- **Service/Algorithm Differentiation**
  - RNNs vs. CNNs: RNNs handle sequential/time series data; CNNs are for images.
  - RCF is for anomaly detection, not forecasting.
  - kNN is for similarity-based classification/regression, not time series forecasting.
  - Seq2Seq models are for sequence-to-sequence tasks (e.g., translation), not generic time series prediction.

- **Common Misconceptions & Gotchas**
  - Increasing layers in a network can worsen overfitting; decreasing layers helps generalization.
  - TF-IDF is not suitable for initializing deep learning models; use word embeddings like word2vec.
  - High learning rate causes oscillation in accuracy/loss, not batch size or dataset shuffling.
  - CNNs are not appropriate for time series sensor data.

- **Decision Patterns for Exam Scenarios**
  - For time series forecasting with limited data: Use Linear Learner (regressor) as a baseline.
  - For predictive maintenance with sequential sensor data: Label faults and use RNNs.
  - For NLP classification with poor performance after tuning: Use pretrained word embeddings.
  - For translation tasks with poor long-sequence performance: Tune attention mechanism hyperparameters.

- **Must-Know Technical Details**
  - SageMaker Linear Learner: `predictor_type='regressor'` for regression tasks.
  - Seq2Seq attention hyperparameters: `attention_type`, `attention_num_hidden`, `attention_coverage_type`.
  - Regularization: L1 (`l1_regularization`), L2 (`l2_regularization`), Dropout (`dropout_rate`).
  - Overfitting solutions: Regularization, dropout, reducing layers.
  - RNNs require labeled sequential data for supervised learning.

- **Implementation Steps & Best Practices**
  - Always label time series data for supervised prediction tasks.
  - Initialize NLP models with domain-specific word embeddings for best results.
  - Regularize and simplify deep models to improve generalization.
  - Tune attention mechanisms for seq2seq models handling long sequences.
  - Monitor validation loss and use early stopping to avoid overfitting.

- **AWS-Specific Configuration Examples**
  ```python
  # Linear Learner for regression
  from sagemaker import LinearLearner
  linear = LinearLearner(role='SageMakerRole', predictor_type='regressor')

  # Seq2Seq with attention
  seq2seq = sagemaker.estimator.Estimator(
      ...,
      hyperparameters={
          'attention_type': 'dot',
          'attention_num_hidden': 256,
          'attention_coverage_type': 'location'
      }
  )

  # Dropout in Keras/TensorFlow
  from tensorflow.keras.layers import Dropout
  model.add(Dropout(0.5))
  ```

- **Thresholds & Parameters**
  - Dropout rates typically range from 0.2 to 0.5.
  - Regularization strength (L1/L2) should be tuned based on validation performance.
  - Learning rates: Start low (e.g., 0.001) and adjust based on training stability.

- **Use Case Scenarios**
  - Air quality forecasting: Linear Learner (regressor) with 1 year of daily data.
  - Predictive maintenance: RNN with labeled sensor data.
  - Sentiment analysis: Deep learning with dropout, regularization, and reduced layers.
  - Machine translation: Seq2Seq with tuned attention for long sentences.

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.