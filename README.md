# Alzheimer's MRI classification with Vision Transformer
Academic deep-learning project: classify brain MRI images into four dementia categories.

## Approach
- PyTorch and SuperGradients ViT-base pretrained on ImageNet
- Dataset split, preprocessing, augmentation, AdamW, label smoothing and early stopping
- Held-out accuracy and confusion matrix evaluation

## Usage
Open `alzheimers_vit.ipynb` in Colab or Jupyter. Install dependencies and use the Kaggle dataset identified in the notebook (sachinkumar413/alzheimer-mri-dataset), subject to its terms. Configure Kaggle credentials securely and check local dataset paths. GPU recommended. Checkpoint files and MRI images are not included.

Recovered from the original training notebook; outputs cleared, personal Drive export cells omitted, and destructive extraction/splitting avoided. Dependencies are historical and unpinned; execution and numeric results have not been revalidated. Educational research only; not a diagnostic system.
