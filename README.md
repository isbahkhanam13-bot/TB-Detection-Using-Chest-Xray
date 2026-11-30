# TB Detection Using Chest X-ray Images

## 1. Project Overview

This project explores the application of Deep Learning in medical imaging through the development of a Convolutional Neural Network (CNN) for binary classification of chest X-ray images into:

- Normal
- Tuberculosis (TB)

The objective is to investigate the potential of CNN-based image classification for automated TB detection.

## 2. Dataset

**Dataset:** Tuberculosis (TB) Chest X-ray Database  
**Source:** Tawsifur Rahman, Kaggle

**Total images:** 4,200

- Normal: 3,500
- Tuberculosis: 700

The dataset contains an imbalanced distribution of the two classes. Class weighting was therefore incorporated during model training.

[Access the dataset](https://www.kaggle.com/datasets/tawsifurrahman/tuberculosis-tb-chest-xray-dataset)

## 3. Methodology

The project workflow included:

1. Image loading and inspection
2. Grayscale conversion
3. Image resizing to 224 × 224 pixels
4. Pixel normalization (0–1)
5. Stratified training, validation, and testing split (70:15:15)
6. CNN architecture development using TensorFlow/Keras
7. Class weighting to address class imbalance
8. Model training with early stopping
9. Evaluation on a held-out test set

## 4. Model Evaluation

The model was evaluated using the following metrics:

- Accuracy
- Sensitivity (Recall)
- Specificity
- Precision
- F1-score
- Area Under the ROC Curve (ROC-AUC)

Detailed numerical results are provided in `model_performance_results.csv`.

The repository also includes the confusion matrix, ROC curve, training accuracy curve, and training loss curve.

## 5. Project Results

The model achieved the following results on the internal held-out test set:

| Metric | Result |
|---|---:|
| Accuracy | 97.30% |
| Sensitivity | 98.10% |
| Specificity | 97.14% |
| Precision | 87.29% |
| F1-score | 92.38% |

**Note:** ROC-AUC is reported in the accompanying results file.

## 6. Repository Contents

- `README.md` – Project documentation
- `confusion_matrix.png` – Confusion matrix
- `roc_curve.png` – ROC curve
- `accuracy_curve.png` – Training and validation accuracy
- `loss_curve.png` – Training and validation loss
- `model_performance_results.csv` – Evaluation metrics

The trained `.keras` model is retained separately and is not currently included in this repository.

## 7. Limitations

This is an educational research prototype and has not been clinically validated.

The reported results represent performance on an internal held-out test set from the same dataset source. They should not be interpreted as evidence of clinical diagnostic performance or generalization to independent clinical populations.

Potential dataset bias, image-source variation, and domain shift require further investigation.

## 8. Future Research Directions

Planned extensions include:

- Independent external validation using a suitably sourced dataset with verified provenance and no overlap with the development data.
- Explainability analysis using Gradient-weighted Class Activation Mapping (Grad-CAM).
- Examination of model attention patterns, including correctly and incorrectly classified images.
- Comparison of internal and external validation performance.

These extensions aim to investigate model generalizability and interpretability in medical imaging.

## 9. Technologies

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## 10. Research and Clinical Disclaimer

This project is intended for educational and research purposes only. It is not a medical device and must not be used for patient diagnosis or clinical decision-making.
