# 🤟 ASL Sign Language Detection using CNN

A deep learning-based real-time system to detect and classify **American Sign Language (ASL)** alphabets (A–Z) using a **Convolutional Neural Network (CNN)** model, built with OpenCV and TensorFlow.

---

## 📌 Table of Contents

- [🎯 Project Objective](#-project-objective)  
- [📷 Visuals](#-visuals)  
- [🧠 Model Architecture](#-model-architecture)  
- [📦 Requirements](#-requirements)  
---

## 🎯 Project Objective

This project aims to bridge communication gaps for the hearing and speech impaired by building an end-to-end ASL alphabet recognition system. The model is trained to classify static hand gestures representing alphabets and can be extended to real-time video input via webcam.

> ℹ️ **Note:**  
> The dataset used to train this model is **private and not included** in this repository to respect data privacy.  
> If you'd like to train or test this project yourself, please use your **own ASL image dataset**.  
> For best results, it is recommended to have **at least 300 images per alphabet class (A–Z)** to ensure sufficient model accuracy and generalization.

---

## 📷 Visuals

### 🔡 ASL Sign Reference  
![ASL Chart](./asl.png)

### 🧱 Model Structure  
![Model Architecture](./model_architecture.png)

---

## 🧠 Model Architecture

- **Input Shape**: `300x300x3` (RGB images)  
- **Convolutional Layers**: 3 sets of `Conv2D + MaxPooling`  
- **Dense Layers**: `Flatten → Dense(128) → Dropout(0.3)`  
- **Output Layer**: `Dense(26)` with `softmax` activation  
- **Loss Function**: `categorical_crossentropy`  
- **Optimizer**: `Adam`  
- **Epochs**: 10–25 (customizable)  
- **Regularization**: Dropout layers and data augmentation  

---

## 📦 Requirements

Install all required packages using:

```bash
pip install -r requirements.txt
```
### 🔁 Project Workflow

```
Image (from Dataset or Webcam)
        ↓
  OpenCV Preprocessing
   (Resize → Normalize)
        ↓
   CNN Model Inference
 (Conv → Pool → Flatten → Dense)
        ↓
   Softmax Probabilities
        ↓
 Argmax → A–Z Predicted Output
        ↓
   Display / Use Prediction
```

