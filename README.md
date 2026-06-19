# 🐶🐱 Dog & Cat Classifier

A Deep Learning-based image classification project that classifies images as either **Dog** or **Cat** using a **Convolutional Neural Network (CNN)**.

---

## 📌 Project Overview

This project uses a CNN architecture to learn visual features from images of dogs and cats and predict the correct class for unseen images.

The model is trained using TensorFlow and Keras and achieves strong performance on the validation dataset.

---

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- OpenCV 

---

## 🧠 Model Architecture

The model consists of:

- Convolutional Layers (Conv2D)
- Max Pooling Layers
- BatchNormalization
- Flatten Layer
- Fully Connected Dense Layers
- Dropout Layers (to reduce overfitting)
- Sigmoid Output Layer for Binary Classification

---

## 📊 Model Performance

| Metric | Value |
|----------|----------|
| Training Accuracy | **88.10%** |
| Training Loss | **0.2179** |
| Validation Accuracy | **81.58%** |
| Validation Loss | **0.4743** |

---

## 🎯 Prediction Labels

| Output | Class |
|--------|-----|
| 0 | Cat 🐱 |
| 1 | Dog 🐶 |

---


## 📊 Dataset

The model was trained using the Kaggle **Dogs vs Cats** dataset created by Salader.

Dataset Link:
https://www.kaggle.com/datasets/salader/dogsvscats

### Dataset Information

- Total Images: ~25,000
- Classes:
  - Dog 🐶
  - Cat 🐱
- Directory Structure:
  - `train/`
  - `test/`


## 📈 Future Improvements

- Data Augmentation
- Hyperparameter Tuning
- Model Deployment
---
