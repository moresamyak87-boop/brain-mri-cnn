# Brain MRI Classification with Convolutional Neural Networks

> **Educational project only.** This model is not a medical device and must not be used to diagnose, screen, or guide treatment.

A learning project exploring how convolutional neural networks (CNNs) can classify brain MRI images. The model predicts one of four dataset labels: **glioma**, **meningioma**, **notumor**, or **pituitary**.

## Project files

- [Open the Google Colab notebook](https://colab.research.google.com/github/moresamyak87-boop/brain-mri-cnn/blob/main/brain_mri_cnn.ipynb)
- [Notebook source](brain_mri_cnn.ipynb)
- [Final model confusion matrix](confusion_matrix_final.png)
- [Training curves from the initial model run](training_curves.png)

## Dataset

This project uses the [Brain Tumor MRI Dataset by Masoud Nickparvar on Kaggle](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset). The Kaggle page lists the dataset under the **CC BY 4.0** license.

The downloaded dataset contains 5,600 images in its original Training folder and 1,600 images in its Testing folder (400 per class). The dataset does not provide patient identifiers.

## Method

- Converted images to grayscale and resized them to **128 × 128** pixels.
- Scaled pixel values to the **0–1** range.
- Built a CNN with three convolutional blocks (32, 64, and 128 filters), ReLU activations, and max pooling.
- Used a 128-unit dense layer and a four-class softmax output.
- For the final model, added random rotation, zoom, and translation augmentation, plus 50% dropout.
- Used Adam with sparse categorical cross-entropy and early stopping based on validation loss.

## Data-quality checks

A file-hash check found:

- **0 exact duplicate files** shared between the original Training and Testing folders.
- **138 duplicate groups** within the original Training folder. Removing redundant copies left **5,429 unique images**.
- The cleaned training collection was split into **4,343 training images** and **1,086 validation images**, with no file overlap between those two splits.

This removes exact duplicate files from the training/validation split, but it does **not** establish patient-level separation. Because patient identifiers are unavailable, images from the same person could still appear in different splits.

## Results

The notebook's recorded evaluations are:

| Model run | Test accuracy | Test loss |
|---|---:|---:|
| Initial CNN (original training folder, before duplicate cleanup) | 86.56% | 1.7775 |
| Final CNN (deduplicated training split, augmentation, and dropout) | 88.69% | 0.9106 |

### Final model: class-level results

| Class | Precision | Recall |
|---|---:|---:|
| Glioma | 93.5% | 72.3% |
| Meningioma | 82.7% | 85.8% |
| Notumor | 86.1% | 99.3% |
| Pituitary | 94.0% | 97.5% |

![Confusion matrix for the final model](confusion_matrix_final.png)

The training-curve image currently in this repository belongs to the **initial model run**, not the final augmented model. It is included as a record of the earlier experiment rather than as the final model's learning curve.

**Important evaluation caveat:** the same 1,600-image test collection was evaluated during more than one model iteration. The final score should therefore be treated as an exploratory result, not as an untouched, independent estimate of real-world performance.

## Limitations

- No patient identifiers are available, so patient-level data splitting could not be performed.
- The test collection was reused during model development.
- The final model's glioma recall is 72.3%, meaning a substantial portion of glioma examples in this test set were not identified by the model.
- Results are from a single recorded run; variation across random seeds was not measured.
- The project uses 2D images and has no external clinical validation.

## Reproducing the project

1. Open the [notebook in Google Colab](https://colab.research.google.com/github/moresamyak87-boop/brain-mri-cnn/blob/main/brain_mri_cnn.ipynb).
2. Select a Colab runtime with a GPU if available.
3. Obtain the dataset from the Kaggle link above and follow the notebook's download/authentication steps.
4. Provide Kaggle credentials through Colab's secure input or secret-management features. **Never commit your Kaggle API key or `kaggle.json` file to GitHub.**
5. Run the notebook cells in order.

## Possible next steps

- Create patient-level splits if patient identifiers become available.
- Evaluate on a genuinely untouched external dataset.
- Compare the CNN with a transfer-learning approach.
- Add explainability methods such as Grad-CAM, while carefully describing their limitations.
- Repeat training with multiple random seeds and report variability.

## Attribution

Dataset: Masoud Nickparvar, [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset), Kaggle, CC BY 4.0 as listed on the dataset page.
