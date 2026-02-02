# Variational Autoencoder (VAE) for Anomaly Detection

This project implements a **Variational Autoencoder (VAE)** for anomaly detection using synthetic data. A baseline autoencoder is also included for comparison. The model is trained on normal data and detects anomalies based on reconstruction error.

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Models](#models)
  - [Autoencoder](#autoencoder)
  - [Variational Autoencoder (VAE)](#variational-autoencoder-vae)
- [Training](#training)
- [Anomaly Detection](#anomaly-detection)
- [Evaluation](#evaluation)


---

## Overview

Anomaly detection is crucial in many domains, such as fraud detection, network intrusion, and predictive maintenance. This project uses **VAE**, a probabilistic extension of the autoencoder, which learns a latent representation of the data and leverages reconstruction error to identify anomalies.

---

## Dataset

Synthetic data is generated for this project:

- **Normal data**: 3 Gaussian clusters in 10 dimensions (4500 samples)
- **Anomalies**: Uniformly distributed outliers (250 samples)
- **Labels**: `0 = normal`, `1 = anomaly`

---

## Models

### Autoencoder

A standard autoencoder is implemented as a baseline:

- Encoder: `10 → 32 → 8`
- Decoder: `8 → 32 → 10`
- Activation: ReLU
- Loss: Mean Squared Error (MSE)
- Training: Only on normal samples

### Variational Autoencoder (VAE)

The core model for anomaly detection:

- Encoder: `10 → 32 → μ (8), log(σ^2) (8)`
- Reparameterization trick applied
- Decoder: `8 → 32 → 10`
- Loss: Reconstruction (MSE) + KL Divergence
- Trained only on normal data

---

## Training

- Autoencoder: 30 epochs, Adam optimizer, learning rate `0.001`
- VAE: 40 epochs, Adam optimizer, learning rate `0.001`
- Training is performed exclusively on normal data to help the model learn the distribution of normal samples.

---

## Anomaly Detection

After training:

1. Compute reconstruction error for all samples using the VAE.
2. Define a threshold as `mean + 3 × std` of reconstruction errors on normal samples.
3. Classify samples with reconstruction error above the threshold as anomalies.

---

## Evaluation

- Evaluation metric: `Precision`, `Recall`, `F1-score` (from `sklearn.metrics.classification_report`)
- Example results:

          precision    recall  f1-score   support
     0.0       0.99      1.00      1.00      4500
     1.0       1.00      0.85      0.92       250

accuracy                           0.99      4750

