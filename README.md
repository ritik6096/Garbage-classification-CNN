# Garbage Classification using CNN

## Overview
This project implements a Convolutional Neural Network (CNN) using PyTorch to classify garbage images into six categories. The model is trained on a labeled image dataset and evaluated using accuracy, confusion matrix, and classification report.

## Classes
- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Load the dataset using `ImageFolder`.
2. Apply image preprocessing:
   - Resize images to **128 × 128**
   - Convert images to tensors
   - Normalize pixel values
3. Split the dataset into:
   - Training set (70%)
   - Validation set (15%)
   - Test set (15%)
4. Create DataLoaders for batch processing.
5. Build a CNN model using:
   - Conv2D layers
   - ReLU activation
   - MaxPooling layers
   - Fully Connected layers
6. Train the model.
7. Evaluate the model on the test dataset.
8. Predict the class of a single image.
9. Generate:
   - Test Accuracy
   - Confusion Matrix
   - Classification Report

## Model Evaluation
- Test Accuracy: **70.79%**

## Folder Structure

```
Garbage-Classification-CNN/
│── Garbage_Classification_CNN.ipynb
│── README.md
│── requirements.txt
│── images/
│    ├── confusion_matrix.png
│    └── sample_prediction.png
```

## Dataset
The dataset contains images belonging to the following six classes:
- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

## Results
- Successfully trained a CNN model for multi-class image classification.
- Achieved **70.79%** test accuracy.
- Evaluated performance using a confusion matrix.
- Generated a classification report including precision, recall, and F1-score.
- Predicted the class of individual images from the validation dataset.

## Requirements

```bash
pip install torch torchvision nump
