## Overview
This repository contains deep learning and machine learning approaches for cervical cell classification using the SIPAKMED dataset.

The project explores deep feature extraction using ResNet18, ResNet50, VGG19, and Vision Transformer (ViT), followed by feature selection and classification using multiple machine learning models.

The repository also includes experiments involving training-time data augmentation and a hybrid quantum-classical neural network for SIPAKMED classification.

## Notebooks

### 1. sipakmed (1).ipynb

Main SIPAKMED deep feature extraction and classification pipeline.

This notebook extracts deep features from SIPAKMED cervical cell images using pretrained ResNet18, ResNet50, VGG19, and Vision Transformer (ViT) models.

The extracted features are evaluated using different feature-selection approaches, including:

- PCA
- SelectKBest
- Variance Threshold
- Mutual Information
- Random Forest feature importance
- Particle Swarm Optimization (PSO)
- Quantum-inspired Particle Swarm Optimization (QPSO)

The selected features are subsequently evaluated using machine learning classifiers including:

- Support Vector Machine (SVM)
- Random Forest
- Logistic Regression
- K-Nearest Neighbors (KNN)
- XGBoost


### 2. sipakmed-data-aug.ipynb

SIPAKMED classification pipeline incorporating training-time image data augmentation.

The notebook applies image transformations such as:

- Random horizontal flipping
- Random vertical flipping
- Random rotation
- Image resizing and normalization

Deep features are extracted using:

- ResNet18
- ResNet50
- VGG19
- Vision Transformer (ViT)

The extracted features are evaluated using feature-selection methods and multiple machine learning classifiers, including SVM, Random Forest, Logistic Regression, KNN, and XGBoost.


### 3. sipakmed-quantum.ipynb

Hybrid quantum-classical classification approach for the SIPAKMED dataset.

This notebook uses deep features extracted from ResNet18, ResNet50, VGG19, and Vision Transformer (ViT).

Mutual Information-based SelectKBest feature selection is applied before the selected features are processed using a hybrid classical-quantum neural network.

The quantum component uses a 4-qubit architecture implemented with Qiskit, including:

- ZZFeatureMap
- RealAmplitudes
- EstimatorQNN
- TorchConnector

The classical and quantum representations are combined for final five-class classification.**

## Project Workflow

The overall workflow can be summarized as:

SIPAKMED Dataset
        ↓
Image Preprocessing
        ↓
Deep Feature Extraction
        ↓
ResNet18 / ResNet50 / VGG19 / ViT
        ↓
Feature Selection
        ↓
Classification
        ↓
Performance Evaluation

An additional experimental pipeline investigates:

Deep Features
        ↓
Mutual Information + SelectKBest
        ↓
Classical Feature Reduction
        ↓
Quantum Neural Network
        ↓
Hybrid Classical-Quantum Classification

## Deep Learning Models

The project investigates the following pretrained architectures:

- ResNet18
- ResNet50
- VGG19
- Vision Transformer (ViT)

- ## Classification Models

The extracted and selected features are evaluated using:

- Support Vector Machine (SVM)
- Random Forest
- Logistic Regression
- K-Nearest Neighbors (KNN)
- XGBoost

A hybrid quantum-classical neural network is additionally investigated in the quantum classification experiment.

## Dataset

This project uses the SIPAKMED dataset for cervical cell image classification.

The dataset contains five cervical cell categories:

- Dyskeratotic
- Koilocytotic
- Metaplastic
- Parabasal
- Superficial-Intermediate

 ## Results

The notebooks generate classification performance metrics including:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrices

The results can be used to compare different deep feature extractors, feature-selection strategies, classical classifiers, and the hybrid quantum-classical approach.

## Technologies

The project uses Python and libraries including:

- PyTorch
- Torchvision
- Scikit-learn
- XGBoost
- Qiskit
- NumPy
- Pandas
- Matplotlib
- Seaborn
