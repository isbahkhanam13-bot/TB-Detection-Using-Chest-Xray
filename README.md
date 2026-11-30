
# TB Detection Using Chest X-ray Images

## 1. Project Overview
This project develops a Convolutional Neural Network (CNN)
to classify chest X-ray images into two categories:
- Normal
- Tuberculosis (TB)

## 2. Dataset
Tuberculosis (TB) Chest X-ray Database
Source: Tawsifur Rahman, Kaggle

Total images: 4,200
- Normal: 3,500
- Tuberculosis: 700

## 3. Methodology
- Image loading and preprocessing
- Grayscale conversion
- Image resizing to 224 x 224
- Pixel normalization
- Training, validation and testing split
- CNN model development using TensorFlow/Keras
- Class weighting to address class imbalance
- Early stopping during training

## 4. Model Evaluation
Evaluation metrics:
- Accuracy
- Sensitivity (Recall)
- Specificity
- Precision
- F1-score
- ROC-AUC

Detailed results are available in:
model_performance_results.csv

## 5. Project Files
- Trained CNN model (.keras)
- Confusion matrix
- ROC curve
- Training accuracy curve
- Training loss curve
- Model performance results

## 6. Limitations
This is an educational research project.
The model has not been clinically validated.
Its performance on external datasets and real-world
clinical populations remains to be established.

## 7. Technologies
- Python
- TensorFlow and Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## 8. Dataset Reference
https://www.kaggle.com/datasets/tawsifurrahman/tuberculosis-tb-chest-xray-dataset
