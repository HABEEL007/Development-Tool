---
name: model-training
description: Use when training or fine-tuning models with PyTorch or TensorFlow.
---

# Model Training

## Rules
1. Split data into train/val/test before anything else; no leakage (split by subject/video, not random frame, when frames are correlated).
2. Set seeds for reproducibility; log hyperparameters, data version, and code commit.
3. Start with a simple baseline and a pretrained model; fine-tune before training from scratch.
4. Check data first: class balance, label quality, sample visualization. Augment appropriately.
5. Overfit a tiny batch first to verify the pipeline works.
6. Use learning-rate scheduling, early stopping, and checkpoint the best model on validation metric.
7. Pick metrics matching the task (F1/mAP/AUC, not just accuracy). Report confusion matrix.
8. Track experiments (TensorBoard, Weights & Biases, MLflow).
9. Use mixed precision and efficient dataloaders (`num_workers`, `pin_memory`) for speed.
10. Evaluate on the test set once, at the end.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
