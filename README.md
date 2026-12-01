# Traffic Congestion Prediction Using Artificial Neural Networks (ANN)

This repository contains an Artificial Neural Network (ANN) binary classification model developed to predict urban traffic congestion based on temporal, weather, environmental, and historical lag features. The model evaluates whether hourly traffic volume on a critical interstate highway will exceed a threshold of **2,000 vehicles**.

## 📌 Project Overview
Urban traffic congestion leads to substantial economic loss, environmental pollution, and reduced quality of life[cite: 2]. This project leverages an Intelligent Transportation Systems (ITS) framework using a deep learning approach (Feed-Forward Multilayer Perceptron) to proactively forecast traffic jams.

- **Dataset:** Metro Interstate Traffic Volume Dataset (I-94 Interstate highway, between Minneapolis and St. Paul, MN, USA)
- **Time Period:** October 2012 to May 2017

## 🛠️ Tech Stack & Model Architecture
- **Language:** Python
- **Libraries:** TensorFlow / Keras, scikit-learn, Pandas, NumPy, Joblib, Matplotlib

### ANN Architecture
- **Input Layer:** Scaled features (`StandardScaler`)
- **Hidden Layer 1:** 128 Neurons (`ReLU` activation)
- **Hidden Layer 2:** 64 Neurons (`ReLU` activation)
- **Hidden Layer 3:** 32 Neurons (`ReLU` activation)
- **Output Layer:** 1 Neuron (`Sigmoid` activation for binary classification)
- **Optimizer & Loss:** `Adam` (`learning_rate = 0.001`) with `binary_crossentropy`

## 📊 Performance Metrics
Evaluated on the test set (20% split):
- **Accuracy:** `95.75%` (`0.9575`)
- **Precision:** `96.51%` (`0.9651`)
- **Recall:** `97.25%` (`0.9725`)
- **F1-Score:** `96.87%` (`0.9687`)

## 🚀 How to Run the Inference Script
1. Clone this repository and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```[cite: 22]
2. Ensure the trained model and preprocessing artifacts (`traffic_classification_model.keras` and `scalers_and_features_classification.pkl`) are available (or run the training section first to generate them).
3. Run the interactive prediction script:
   ```bash
   python trafficmodel.py
   ```[cite: 19, 23]
4. Enter the requested temporal, weather, environmental, and 1–6 hour lagged traffic features when prompted to check whether a traffic jam (`> 2,000` vehicles/hr) is expected.
