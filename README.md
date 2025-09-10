# CNN for Fashion MNIST Image Classification

This project is an implementation of a Convolutional Neural Network (CNN) designed for image classification. The model is built using TensorFlow and trained on the popular Fashion MNIST dataset to categorize different fashion items. The project achieved a final test accuracy of **86.36%**.

This repository contains the source code and documentation from the university project report, "Image Classification using Deep Learning".

## About The Project

The goal of this project was to explore the application of CNNs, a powerful deep learning algorithm, for a fundamental computer vision task. The model was successfully trained to recognize and classify various fashion products from grayscale images.

### Key Features
* **Model:** A custom-built sequential CNN architecture.
* **Framework:** Built with TensorFlow, a leading open-source library for AI.
* **Dataset:** Trained and evaluated on the Fashion MNIST dataset, which contains 70,000 images across 10 categories.
* **Performance:** Achieved a strong classification accuracy of 86.36% on the test set.

## Model Architecture

The CNN was designed with a sequential architecture consisting of the following layers:

* **Conv2D Layer 1:** 32 filters (3x3 kernel size) with ReLU activation, processing an input shape of (28, 28, 1).
* **MaxPooling2D Layer:** 2x2 pool size to reduce spatial dimensions.
* **Conv2D Layer 2:** 64 filters (3x3 kernel size) with ReLU activation.
* **MaxPooling2D Layer:** 2x2 pool size.
* **Flatten Layer:** To convert the 2D feature maps into a 1D vector.
* **Dense Layer:** 128 neurons with ReLU activation.
* **Dense Layer:** 64 neurons with ReLU activation.
* **Output Layer (Dense):** 10 neurons corresponding to the 10 fashion classes, using a softmax activation function to produce probabilities.

## Results

After training for 10 epochs, the model's performance was evaluated on the unseen test set of 10,000 images.

* **Final Test Accuracy:** 86.36%

### Training Performance
*(Tip: Save the accuracy graph from page 2 of your report as an image file (e.g., `accuracy_graph.png`) and add it to your repository. The line below will then display it.)*

![Training and Validation Accuracy](./accuracy_graph.png)


### Prerequisites

Make sure you have Python installed. You will also need the following libraries:
* tensorflow
* matplotlib
* numpy


