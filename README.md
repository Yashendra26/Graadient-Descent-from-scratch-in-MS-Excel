# Graadient-Descent-from-scratch-in-MS-Excel
Built a neural network from scratch in Microsoft Excel by manually implementing forward propagation, backpropagation, and gradient descent without using any machine learning libraries.
# Neural Network from Scratch in Microsoft Excel

> A feedforward neural network implemented entirely in Microsoft Excel using manual forward propagation, backpropagation, and gradient descent.

![Excel](https://img.shields.io/badge/Built%20With-Microsoft%20Excel-green)
![ML](https://img.shields.io/badge/Machine%20Learning-From%20Scratch-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## Overview

This project demonstrates how a neural network can be implemented **entirely in Microsoft Excel** without using Python, TensorFlow, PyTorch, Scikit-learn, or any other machine learning libraries.

The objective of this project was not to build the fastest neural network but to gain an in-depth understanding of how neural networks actually learn.

Every mathematical operation—including forward propagation, loss computation, backpropagation, gradient calculation, and parameter updates—is performed manually using Excel formulas.

---

## Motivation

Machine learning libraries abstract away much of the learning process.

While building models using TensorFlow or PyTorch is straightforward, it is easy to overlook what actually happens during training.

To understand the underlying mathematics, I implemented the complete training process from scratch in Microsoft Excel.

This project helped me understand:

- How neurons process information
- How forward propagation works
- How loss is calculated
- How gradients are computed
- How backpropagation updates weights
- How gradient descent minimizes the loss over time

---

# Features

- Feedforward Neural Network
- Hidden Layer Implementation
- Manual Forward Propagation
- Manual Backpropagation
- Gradient Descent Optimization
- Mean Squared Error (MSE) Loss
- Weight Initialization
- Bias Updates
- Epoch-wise Training
- Loss Reduction Visualization
- Built completely inside Microsoft Excel

---

# Neural Network Architecture

```

Input (x)
│
▼
Hidden Layer
(2 Neurons)
│
▼
Output Layer
│
▼
Prediction (ŷ)

```

*(Replace this section with an architecture diagram later.)*

Example:

```
Images/architecture.png
```

---

# Project Structure

```

Neural-Network-From-Scratch-Excel/

│
├── Excel/
│ └── Neural_Network.xlsx
│
├── Images/
│ ├── architecture.png
│ ├── excel_layout.png
│ ├── loss_curve.png
│ └── training_process.png
│
├── README.md
│
└── LICENSE
