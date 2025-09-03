# Handwritten Digit Recognition using Neural Networks

A **Handwritten Digit Recognition** system implemented using **Python** and **TensorFlow/Keras**.  
The model is trained to recognize handwritten digits (0–9) from 28×28 pixel images and demonstrates the full workflow of a machine learning project: data preprocessing, model building, training, evaluation, and prediction.

---

## Dataset
- **42,000 labeled images** of handwritten digits.  
- Each row represents one image: the **first column** is the label (0–9), remaining columns are **pixel values**.  
- Data preprocessing includes numeric conversion, missing value handling, normalization, and reshaping for neural network input.

---

## Features
- Normalized pixel values and applied **one-hot encoding** for labels.  
- Neural network architecture:
  - **Flatten layer:** converts 28×28 images to a vector of length 784  
  - **Dense layer (128 neurons, ReLU)**  
  - **Dense layer (64 neurons, ReLU)**  
  - **Output layer (10 neurons, Softmax)**  
- Optimizer: **Adam**, Loss: **categorical cross-entropy**  
- **Training:** 10 epochs, batch size 32, with 80/20 train-validation split  
- Achieved **~97% validation accuracy*
