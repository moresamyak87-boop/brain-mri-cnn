# Application of CNNs in Biomedical Image Analysis

> ⚠️ Educational research project. NOT a medical device or diagnostic tool.

## Overview
A small CNN trained to classify 2D brain MRI slices into four classes
(glioma, meningioma, notumor, pituitary). Built to learn CNN methodology,
including how data leakage inflates results.

## Dataset
Dataset author: Masoud Nickparvar (Kaggle).
Brain Tumor MRI Dataset (Masoud Nickparvar, Kaggle), CC BY 4.0, as listed on the Kaggle dataset page. Compiled from several public datasets, as credited on the Kaggle dataset page: https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset 5600 training files, 1600 test files
(400 per class in test). No patient identifiers.

## Methods
- Grayscale, resized to 128x128, pixel values scaled to 0-1
- 3 conv blocks (32/64/128 filters, ReLU, max pooling), dense layer, softmax
- Final model: data augmentation (rotation, zoom, shift), dropout 0.5,
  early stopping on validation loss
- Seed 42; GPU results may vary slightly between runs

## Data leakage analysis
- Exact-duplicate check: 0 identical files between Training and Testing
- 138 duplicate groups inside Training (171 redundant files); removed
  before re-splitting (5429 unique -> 4343 train / 1086 validation)
- First model's validation accuracy (0.9973) was inflated; deduplicated
  validation was ~0.95
- Not controllable: no patient IDs, so same-patient slices may span splits

## Results (test set, 1600 images)
| Model | Accuracy | Loss |
![Confusion matrix, final model](confusion_matrix_final.png)
|---|---|---|
| Baseline CNN (trained with duplicates) | 0.8825 | 1.7902 |
| Final CNN (deduplicated, augmentation + dropout) | 0.8869 | 0.9106 |

Final model per class:
| Class | Precision | Recall |
|---|---|---|
| glioma | 0.935 | 0.723 |
| meningioma | 0.827 | 0.858 |
| notumor | 0.861 | 0.993 |
| pituitary | 0.940 | 0.975 |

Images: training_curves.png, confusion_matrix_final.png

Note: the test set was evaluated twice (baseline, then final model), so
the final score is not a fully untouched estimate.

## Limitations
- Unexplained ~6-point gap between validation and test accuracy
  (possible distribution shift or same-patient leakage)
- Low glioma recall: many gliomas were missed
- Single run per model; run-to-run variation not measured
- 2D slices only, no external or clinical validation
- Not for diagnosis

## Reproduce
Colab notebook link, GPU runtime, Kaggle API key (never commit it).

## Future work
Patient-level splits, transfer learning, Grad-CAM, multiple seeds.
