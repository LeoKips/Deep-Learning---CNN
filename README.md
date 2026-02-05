# Convolutional Neural Network (CNN) — Binary Image Classifier

## Overview

This repository contains a Jupyter Notebook that implements a simple Convolutional Neural Network (CNN) using TensorFlow Keras to perform binary image classification (example: cats vs dogs).

- Notebook: [cnn.ipynb](cnn.ipynb)

The notebook demonstrates data preprocessing with `ImageDataGenerator`, model building (convolution, pooling, flattening, dense), training, and making single-image predictions.

## Features

- Data augmentation and preprocessing using `ImageDataGenerator`.
- A Sequential Keras model with two convolutional blocks and a fully connected classifier.
- Model training with validation and a single-image prediction example.

## Notebook Walkthrough

- **Part 1 — Data Preprocessing**: Sets up `ImageDataGenerator` for training and test sets. Training uses rescaling, shear, zoom, horizontal flip.
- **Part 2 — Building the CNN**: Constructs a Sequential model with:
  - `Conv2D(32, 3x3)` + `ReLU` + `MaxPooling2D`
  - Second `Conv2D` + pooling
  - `Flatten()` + `Dense(128, relu)` + output `Dense(1, sigmoid)`
- **Part 3 — Training**: Compiles with `adam` optimizer, `binary_crossentropy` loss, and trains via `cnn.fit(..., epochs=25)`.
- **Part 4 — Single Prediction**: Loads a single image, preprocesses to `64x64`, predicts and maps output to `cat`/`dog`.

