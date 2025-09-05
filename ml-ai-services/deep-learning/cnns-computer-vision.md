# CNNs & Computer Vision

## Core Knowledge & Implementation Details

- **AWS Services for Computer Vision**
  - **Amazon SageMaker**: Primary service for building, training, and deploying deep learning models (CNNs, object detection, image classification, semantic segmentation, pose estimation).
  - **Amazon Rekognition**: Managed service for image/video analysis (label detection, face recognition, object detection) but less customizable than SageMaker for custom models.
  - **SageMaker Built-in Algorithms**:
    - *Image Classification (TensorFlow/MXNet)*: For classifying images into categories (e.g., lion vs. cheetah).
    - *Object Detection (TensorFlow/MXNet)*: For locating and classifying multiple objects within images (e.g., corrosion spots, people counting).
    - *Semantic Segmentation (MXNet)*: For pixel-level classification (e.g., identifying hair regions).
    - *Pose Estimation*: For extracting human body keypoints (e.g., yoga pose correctness).

- **CNN Architecture for Classification**
  - Use convolutional and pooling layers for feature extraction.
  - Final layer: Dense (fully connected) layer with nodes equal to number of classes.
  - **Activation Function**: Use `Softmax` on the output layer for multiclass probability distribution.
    ```python
    import tensorflow as tf
    model.add(tf.keras.layers.Dense(10, activation='softmax'))
    ```

- **Transfer Learning Implementation**
  - Initialize model with **pre-trained weights** for all layers except the last fully connected layer.
  - Replace last layer to match number of target classes; train only this layer initially, then optionally fine-tune earlier layers.
    ```python
    base_model = tf.keras.applications.ResNet50(weights='imagenet', include_top=False)
    x = base_model.output
    x = tf.keras.layers.GlobalAveragePooling2D()(x)
    predictions = tf.keras.layers.Dense(num_classes, activation='softmax')(x)
    model = tf.keras.models.Model(inputs=base_model.input, outputs=predictions)
    ```

- **Data Augmentation for Small Datasets**
  - Use image transformations (rotation, translation, inversion, flipping, scaling) to artificially increase dataset size and diversity.
    ```python
    from tensorflow.keras.preprocessing.image import ImageDataGenerator
    datagen = ImageDataGenerator(rotation_range=20, width_shift_range=0.2, height_shift_range=0.2, horizontal_flip=True)
    ```

- **Regularization to Prevent Overfitting**
  - Techniques: Dropout, L2 regularization, data augmentation.
  - Dropout example:
    ```python
    model.add(tf.keras.layers.Dropout(0.5))
    ```
  - Use when training accuracy > validation accuracy (e.g., 90% vs. 80%).

- **Choosing Algorithms for Image Tasks**
  - *Image Classification*: Use CNNs for single-label image tasks.
  - *Object Detection*: Use for counting objects or locating multiple regions (e.g., people in yoga class, corrosion spots).
  - *Semantic Segmentation*: Use for pixel-level tasks (e.g., hair segmentation).
  - *Pose Estimation*: Use for extracting body keypoints (e.g., yoga pose correctness).
  - *XGBoost*: Not suitable for raw image data; use only for tabular features.

- **Encoding High Cardinality Categorical Features**
  - Use **Similarity Encoding** in SageMaker Data Wrangler for noisy, misspelled, high-cardinality categorical data (e.g., medication names).
    - Creates embeddings (vectors of real numbers) that group similar strings together.
    - Avoid one-hot encoding for high cardinality due to dimensionality explosion.

- **Hyperparameter Tuning**
  - Use **Hyperband** for efficient parallel hyperparameter search:
    - Stops underperforming jobs early.
    - Allocates more resources to promising configurations.
    - Minimizes compute time compared to grid/random/Bayesian search.
    - Supported in SageMaker hyperparameter tuning jobs.

- **Image Classification Example in SageMaker**
  - Use built-in TensorFlow/MXNet image classification algorithm for binary or multiclass tasks.
    - Input: Labeled images.
    - Output: Class probabilities (e.g., lion vs. cheetah).

- **Object Detection for Counting and Localization**
  - Use object detection models to count people (yoga class), detect corrosion spots, or locate logos.
    - Output: Bounding boxes and class labels.

- **Data Augmentation for Imbalanced Classes**
  - Augment minority class images (e.g., corrosion present in only 0.1% of photos) to balance dataset and improve model performance.

---

## Exam-Critical Points

- **Activation Functions**
  - *Softmax*: Only use for final layer in multiclass classification to output probability distribution.
  - *ReLU*: Use in hidden layers, not for output layer in classification.
  - *Dropout*: Not an activation function; used for regularization.

- **Transfer Learning Decision Tree**
  - *Pre-trained weights*: Use for all layers except last layer.
  - *Last layer*: Replace to match new task/classes.
  - *Random weights*: Do NOT use for transfer learning.

- **Data Augmentation vs. Data Collection**
  - *Augmentation*: Preferred for small datasets; increases effective sample size.
  - *Collecting new data*: More effort, not always feasible.
  - *Reducing classes*: Not a long-term solution.

- **Regularization vs. Model Complexity**
  - *Overfitting*: High training accuracy, lower validation accuracy; fix with regularization.
  - *Underfitting*: Both accuracies low; fix by increasing model size or training time.

- **Algorithm Selection for Image Tasks**
  - *CNN*: Best for image classification and logo detection.
  - *Object Detection*: Best for counting objects and locating regions.
  - *Semantic Segmentation*: Best for pixel-level classification.
  - *Pose Estimation*: Best for body keypoint extraction.
  - *XGBoost/k-NN/PCA/RNN*: Not suitable for raw image tasks.

- **Encoding Categorical Features**
  - *Similarity Encoding*: Best for high cardinality, noisy, misspelled categorical data.
  - *One-hot Encoding*: Not scalable for high cardinality.
  - *Ordinal Encoding*: Not suitable for non-ordinal categories.

- **Hyperparameter Tuning Techniques**
  - *Hyperband*: Most efficient for large parallel searches; stops poor jobs early.
  - *Grid/Random/Bayesian*: Less efficient, do not dynamically allocate resources.

- **AWS Service Selection**
  - *SageMaker*: Use for custom deep learning models, hyperparameter tuning, data processing.
  - *Rekognition*: Use for managed image/video analysis, not for custom training.

- **Common Misconceptions**
  - *XGBoost for images*: Incorrect; XGBoost is for tabular data.
  - *Semantic Segmentation for object counting*: Overkill; use object detection for counting.
  - *GANs for analysis*: Not for classification or detection tasks.
  - *OCR for image classification*: Not applicable unless extracting text.

- **Implementation Patterns**
  - *Object detection for counting*: Use bounding boxes to count instances.
  - *Pose estimation for correctness*: Extract keypoints, compare angles/positions to reference poses.
  - *Data augmentation for minority classes*: Focus on augmenting images with rare features.

- **Technical Specifications**
  - *Softmax output*: Produces N probabilities summing to 1 for N classes.
  - *Dropout rate*: Typical values 0.2–0.5.
  - *Hyperband*: Requires definition of max resources per configuration (e.g., epochs).

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.