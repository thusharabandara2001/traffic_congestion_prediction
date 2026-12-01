# Traffic Congestion Prediction Using Artificial Neural Networks (ANN)

This repository contains an Artificial Neural Network (ANN) binary classification model developed to predict urban traffic congestion based on temporal, weather, environmental, and historical lag features[cite: 2, 3, 4, 6, 13]. The model evaluates whether hourly traffic volume on a critical interstate highway will exceed a threshold of **2,000 vehicles**[cite: 3, 5, 13].

## 📌 Project Overview
Urban traffic congestion leads to substantial economic loss, environmental pollution, and reduced quality of life[cite: 2]. This project leverages an Intelligent Transportation Systems (ITS) framework using a deep learning approach (Feed-Forward Multilayer Perceptron) to proactively forecast traffic jams[cite: 2, 6].

- **Dataset:** Metro Interstate Traffic Volume Dataset (I-94 Interstate highway, between Minneapolis and St. Paul, MN, USA)[cite: 3]
- **Time Period:** October 2012 to May 2017[cite: 3]

## 🛠️ Tech Stack & Model Architecture
- **Language:** Python[cite: 23]
- **Libraries:** TensorFlow / Keras, scikit-learn, Pandas, NumPy, Joblib, Matplotlib[cite: 14, 22]

### ANN Architecture
- **Input Layer:** Scaled features (`StandardScaler`)[cite: 6, 15]
- **Hidden Layer 1:** 128 Neurons (`ReLU` activation)[cite: 6, 15]
- **Hidden Layer 2:** 64 Neurons (`ReLU` activation)[cite: 6, 15]
- **Hidden Layer 3:** 32 Neurons (`ReLU` activation)[cite: 6, 15]
- **Output Layer:** 1 Neuron (`Sigmoid` activation for binary classification)[cite: 6, 15]
- **Optimizer & Loss:** `Adam` (`learning_rate = 0.001`) with `binary_crossentropy`[cite: 6, 15]

## 📊 Performance Metrics
Evaluated on the test set (20% split):
- **Accuracy:** `95.75%` (`0.9575`)[cite: 6, 8, 15]
- **Precision:** `96.51%` (`0.9651`)[cite: 8, 15]
- **Recall:** `97.25%` (`0.9725`)[cite: 10, 15]
- **F1-Score:** `96.87%` (`0.9687`)[cite: 10, 15]

## 🚀 How to Run the Inference Script
1. Clone this repository and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```[cite: 22]
2. Ensure the trained model and preprocessing artifacts (`traffic_classification_model.keras` and `scalers_and_features_classification.pkl`) are available (or run the training section first to generate them)[cite: 17, 19].
3. Run the interactive prediction script:
   ```bash
   python trafficmodel.py
   ```[cite: 19, 23]
4. Enter the requested temporal, weather, environmental, and 1–6 hour lagged traffic features when prompted to check whether a traffic jam (`> 2,000` vehicles/hr) is expected[cite: 3, 5, 17, 18, 19].
