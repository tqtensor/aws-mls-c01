# Transfer Learning & Regularization

## Core Knowledge & Implementation Details

- **Transfer Learning with Pretrained Models (Image Classification/Detection)**
  - Use pretrained models (e.g., on ImageNet) as a starting point for new tasks with limited data.
  - **Implementation:**  
    - Load the pretrained model (e.g., ResNet, VGG) with all layers and weights except the final classification layer.
    - Replace the last fully connected (FC) layer to match the number of classes in your custom dataset.
    - Initialize the new FC layer with random weights; keep all other layers' pretrained weights.
    - Example (PyTorch):  
      ```python
      model = torchvision.models.resnet50(pretrained=True)
      num_ftrs = model.fc.in_features
      model.fc = nn.Linear(num_ftrs, num_custom_classes)
      ```
    - Fine-tune: Optionally freeze earlier layers and train only the last few layers, or unfreeze all for full fine-tuning.

- **Data Augmentation for Small Datasets**
  - Artificially increase dataset size and diversity using transformations (rotation, flipping, cropping, brightness, etc.).
  - Helps reduce overfitting and improves generalization.
  - Example (PyTorch):  
    ```python
    transform = transforms.Compose([
        transforms.RandomHorizontalFlip(),
        transforms.RandomRotation(10),
        transforms.ColorJitter(brightness=0.2, contrast=0.2),
        transforms.ToTensor()
    ])
    ```

- **Regularization Techniques**
  - **L2 Regularization (Weight Decay):** Penalizes large weights to prevent overfitting.
    - Add `weight_decay` parameter in optimizer (e.g., `torch.optim.Adam(model.parameters(), lr=0.001, weight_decay=1e-5)`).
  - **Dropout:** Randomly disables a fraction of neurons during training to prevent co-adaptation.
    - Increase dropout rate (e.g., from 0.2 to 0.5) to reduce overfitting.
    - Example (Keras): `model.add(Dropout(0.5))`

- **Model Complexity and Feature Engineering**
  - Reduce model complexity (e.g., fewer layers, smaller dense layers) if overfitting is observed.
  - Decrease the number of feature combinations to avoid overfitting; too many features can increase variance.

- **Bias vs. Variance Diagnosis**
  - **High Training & Validation Error (Low Accuracy):** Underfitting (high bias). Solution: Add more data, increase model complexity, or improve feature engineering.
  - **Low Training Error, High Validation/Test Error:** Overfitting (high variance). Solution: Use regularization, dropout, data augmentation, or reduce model complexity.

- **Model Pruning for Inference Optimization**
  - Use **Amazon SageMaker Debugger** to analyze weights, gradients, biases, and activation outputs.
  - Compute filter ranks (e.g., L1 norm of convolutional filters) to identify low-importance filters.
  - Prune (remove) low-ranking filters to reduce model size and inference latency.
  - Retrain the pruned model to recover accuracy.
  - **Not** done via CloudWatch or Model Monitor; use SageMaker Debugger specifically.

- **AWS Service Usage Patterns**
  - **Amazon SageMaker Debugger:** For model introspection (weights, gradients, activations) and pruning.
  - **Amazon SageMaker Model Monitor:** For monitoring deployed model performance (e.g., drift, bias, latency), **not** for training optimization.
  - **Amazon SageMaker Ground Truth:** For data labeling, **not** for model optimization or pruning.
  - **Amazon CloudWatch:** For monitoring metrics, **not** for model introspection or pruning.

- **Hyperparameter Optimization (HPO)**
  - Use SageMaker HPO for tuning hyperparameters **only if not already done** (e.g., grid search completed).
  - If both training and validation accuracy are low after HPO, focus on increasing data or model capacity.

- **Common Use Cases**
  - Small, domain-specific datasets: Use transfer learning with data augmentation and regularization.
  - Edge/embedded deployment: Use model pruning (via SageMaker Debugger) to reduce memory and latency.
  - Overfitting: Apply dropout, L2 regularization, data augmentation, and reduce feature combinations.

---

## Exam-Critical Points

- **Transfer Learning Initialization**
  - Always initialize with pretrained weights for all layers **except** the last FC layer, which must be replaced to match the new task/classes.
  - Do **not** initialize all layers with random weights if using transfer learning.

- **Overfitting vs. Underfitting Remedies**
  - **Overfitting:** Increase regularization (L2), increase dropout, use data augmentation, decrease feature combinations, or reduce model complexity.
  - **Underfitting:** Add more data, increase model complexity, or improve feature engineering.

- **AWS Service Differentiators**
  - **SageMaker Debugger:** For model internals and pruning.
  - **SageMaker Model Monitor:** For post-deployment monitoring (drift, bias, latency).
  - **SageMaker Ground Truth:** For data labeling, not model optimization.
  - **CloudWatch:** For monitoring metrics, not for model introspection or pruning.

- **Common Misconceptions**
  - Increasing learning rate or epochs does **not** solve overfitting; it may worsen it.
  - Decreasing regularization or dropout increases overfitting.
  - Increasing feature combinations can increase overfitting, not reduce it.
  - Model pruning is **not** performed via CloudWatch or Model Monitor.

- **Decision Patterns**
  - If training accuracy is high but test accuracy is low: Overfitting → Regularization, dropout, data augmentation, pruning.
  - If both accuracies are low: Underfitting → More data, more complex model, better features.
  - For edge/low-resource deployment: Use model pruning (via SageMaker Debugger).

- **Technical Details**
  - Dropout rates typically range from 0.2 to 0.5; increase to combat overfitting.
  - L2 regularization (weight decay) values typically range from 1e-5 to 1e-3.
  - Pruning filters in CNNs can significantly reduce inference time and memory usage with minimal accuracy loss.

- **Implementation Steps for Pruning with SageMaker Debugger**
  1. Train model with SageMaker Debugger enabled to collect weights/activations.
  2. Analyze filter importance (e.g., L1 norm).
  3. Remove/prune low-importance filters.
  4. Retrain the pruned model.
  5. Deploy and monitor inference latency.

- **Exam Gotchas**
  - Do **not** select options that suggest increasing model complexity or feature combinations for overfitting scenarios.
  - Do **not** use Model Monitor or CloudWatch for model pruning or introspection.
  - Always check if HPO has already been performed before suggesting it.

- **Must-Know AWS Code/Config Examples**
  - **Transfer Learning (PyTorch):**
    ```python
    model = torchvision.models.resnet50(pretrained=True)
    model.fc = nn.Linear(model.fc.in_features, num_classes)
    ```
  - **L2 Regularization:**
    ```python
    optimizer = torch.optim.Adam(model.parameters(), lr=0.001, weight_decay=1e-5)
    ```
  - **Dropout (Keras):**
    ```python
    model.add(Dropout(0.5))
    ```
  - **Data Augmentation (PyTorch):**
    ```python
    transforms.Compose([
        transforms.RandomHorizontalFlip(),
        transforms.RandomRotation(10),
        transforms.ColorJitter(brightness=0.2, contrast=0.2),
        transforms.ToTensor()
    ])
    ```

---

## References

- [AWS ML Exam Guide](https://docs.aws.amazon.com/machine-learning/latest/dg/model-fit-underfitting-vs-overfitting.html)  
- [SageMaker Debugger Pruning Example](https://aws.amazon.com/blogs/machine-learning/pruning-machine-learning-models-with-amazon-sagemaker-debugger-and-amazon-sagemaker-experiments/)  
- [KDnuggets: Prevent Overfitting](https://www.kdnuggets.com/2019/12/5-techniques-prevent-overfitting-neural-networks.html)

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.