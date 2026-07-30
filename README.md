# AI-ML Assignment 8
## Handwritten Digit Recognition using Artificial Neural Networks (ANN)

# Objective

The objective of this assignment is to develop an Artificial Neural Network (ANN) capable of recognizing handwritten digits (0–9) using the MNIST Handwritten Digits Dataset. The model learns complex patterns from pixel values and accurately classifies handwritten digits through supervised deep learning techniques.

---

# Dataset

**Dataset Name:** MNIST Handwritten Digits Dataset

**Source:** Kaggle

Dataset Link:
https://www.kaggle.com/datasets/oddrationale/mnist-in-csv

> Note: The dataset has **not** been uploaded to this repository. Please download it directly from the Kaggle link above.

---

# Libraries Used

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

---

# Methodology

### 1. Data Understanding

- Loaded the dataset using Pandas.
- Displayed the first five records.
- Identified input features and target variable.
- Checked dataset dimensions and summary.
- Visualized one handwritten digit.

### 2. Data Preprocessing

- Checked for missing values.
- Separated features and target variable.
- Normalized pixel values from 0–255 to 0–1.
- Split the dataset into training (80%) and testing (20%).
- Applied One-Hot Encoding to target labels.

### 3. Model Development

An Artificial Neural Network (ANN) was built using TensorFlow/Keras with the following architecture:

- Input Layer (784 neurons)
- Hidden Layer 1 – 128 neurons (ReLU)
- Hidden Layer 2 – 64 neurons (ReLU)
- Output Layer – 10 neurons (Softmax)

Model Configuration:

- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 10
- Batch Size: 32

### 4. Model Evaluation

The trained model was evaluated using:

- Test Accuracy
- Confusion Matrix
- Classification Report
- Accuracy vs Epoch Graph
- Loss vs Epoch Graph

---

# Model Architecture

```
Input Layer (784)

↓

Dense Layer (128, ReLU)

↓

Dense Layer (64, ReLU)

↓

Output Layer (10, Softmax)
```

---

# Results

- Successfully classified handwritten digits from 0–9.
- Achieved high classification accuracy (approximately 98–99%).
- Training and validation loss decreased steadily.
- Confusion matrix showed very few misclassifications.
- Classification report demonstrated high Precision, Recall, and F1-Score for all digit classes.

---

# Conclusion

The Artificial Neural Network effectively classified handwritten digits from the MNIST dataset with excellent accuracy. Hidden layers enabled the model to learn complex image features, resulting in highly accurate predictions. Compared to traditional machine learning algorithms, deep learning automatically extracts meaningful features from raw image data, eliminating the need for manual feature engineering. However, ANN models require greater computational resources and longer training times. Overall, the implemented ANN proved to be an efficient and reliable solution for handwritten digit recognition.

---

# Repository Structure

```
Assignment-8/
│
├── Assignment-8.ipynb
├── README.md
└── requirements.txt (Optional)
```

---

# Author

**Name:** Vansheeka Jain

**Registration Number:** 23BCE11023

**Application Number:** IN26011061

**Assignment:** AI-ML Assignment 8

**Topic:** Handwritten Digit Recognition using Artificial Neural Networks (ANN)
