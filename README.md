# Lung Cancer Detection using Sequential CNN

This project implement deep learning models for classifying lung cancer images into three categories: **Normal**, **Malignant**, and **Benign** using a Convolutional Neural Network (CNN).

## Overview

Lung cancer is one of the leading causes of cancer-related deaths worldwide. Early and accurate detection is crucial for effective treatment. This project leverages a deep learning approach (CNN) to classify lung CT scan images into three classes:

- **Normal**
- **Malignant**
- **Benign**

## Dataset

- **Source:** https://www.kaggle.com/datasets/adityamahimkar/iqothnccd-lung-cancer-dataset
- **Classes:** Normal, Malignant, Benign
- **Format:** Images (PNG/JPG)
- **Details:**
  - **Normal cases:** 416 images
  - **Malignant cases:** 561 images
  - **Benign cases:** 120 images

## Model Summary

- **Model:** Sequential CNN with multiple convolutional, batch normalization, dropout and dense layers
- **Training Details:** 
  - Loss Function: categorical_crossentropy
  - Optimizer: Adam (learning_rate=0.0001)
  - Epochs: 35
  - Batch Size: 16
- **Prediction:** Outputs predicted class for each test image
- **Evaluation Results:**
  - **Validation Accuracy:** 0.98636
  - **Validation Loss:** 0.77701

<br>
  <div align="center">
   <table>
   <tr>
      <td align="center"><b>Confusion Matrix</b></td>
      <td align="center"><b>Accuracy-Loss Curve</b></td>
   </tr>
   <tr>
      <td><img src="Images/confusion_matrix.png" alt="Confusion Matrix" width="450"/></td>
      <td><img src="Images/accuracy_loss_curve.png" alt="Accuracy-Loss Curve" width="450"/></td>
   </tr>
   </table>
</div>