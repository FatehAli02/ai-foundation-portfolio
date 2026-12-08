# Module 04 — Machine Learning Specialization: Course 2

## _Advance Learning Algorithms_

## Overview

This module covers the second course of the Machine Learning Specialization: advanced learning algorithms. It focuses on neural networks and how to build and train them.

## Learning Objectives

- Understand how neural networks work, including layers, activations, and forward propagation.
- Implement neural networks for prediction.
- Understand how neural networks are trained.
- Practice building and evaluating models.

## Topics Covered

### 1. Neural Networks [`↗`](01-neural-networks/)

**Notebook: [`1.1-binary-classification-with-tensorflow.ipynb`](01-neural-networks/1.1-binary-classification-with-tensorflow.ipynb) — Binary Classification with TensorFlow**

- Loading and inspecting the breast cancer dataset (features, class distribution, missing values)
- Stratified train/test split and feature scaling with `StandardScaler`
- Building a neural network with `tf.keras.Sequential` and `Dense` layers (ReLU hidden layers, sigmoid output)
- Compiling with the Adam optimizer and binary cross-entropy loss
- Training with a validation split and plotting accuracy and loss curves
- Evaluating on the test set with accuracy and a classification report

**Notebook: [`1.2-neural-nets-forward-propagation.ipynb`](01-neural-networks/1.2-neural-nets-forward-propagation.ipynb) — Forward Propagation from Scratch**

- Setting up weights and biases for a small network (2 inputs, 3 hidden units, 1 output)
- Implementing the ReLU and sigmoid activation functions with NumPy
- Computing each layer's output with matrix multiplication (`np.dot`) and biases
- Converting the output probability to a class using a 0.5 threshold

### 2. Neural Networks Training [`↗`](02-neural-networks-training/)

**Notebook: [`2.1-softmax-&-activation-functions.ipynb`](02-neural-networks-training/2.1-softmax-&-activation-functions.ipynb) — Softmax & Activation Functions**

- Implementing the linear, sigmoid, and ReLU activation functions with NumPy and plotting them together
- Implementing softmax to turn logits into class probabilities that sum to 1, and picking the class with `np.argmax`
- Making softmax numerically stable by subtracting the maximum logit, shown with very large logits (1000–1002)
- Building softmax regression by hand: weights `W` (3×2) and biases `b`, logits via `np.dot(W, x) + b`, then softmax and prediction
- Using TensorFlow for softmax with `tf.nn.softmax` and computing `SparseCategoricalCrossentropy(from_logits=True)` loss

## Environment and Dependencies

Notebooks are developed using Python and Jupyter Notebook in an Anaconda environment. Dependencies are maintained in the repository's root `requirements.txt`.

## Completion Details

- **Start Date:** December 3, 2026
- **Completion Date:** -
- **Status:** In Progress
