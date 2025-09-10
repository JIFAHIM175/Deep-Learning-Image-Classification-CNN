# CNN for Fashion MNIST Image Classification

This project is an implementation of a Convolutional Neural Network (CNN) designed for image classification[cite: 83]. [cite_start]The model is built using TensorFlow and trained on the popular Fashion MNIST dataset to categorize different fashion items. [cite_start]The project achieved a final test accuracy of **86.36%**.

This repository contains the source code and documentation from the university project report, "Image Classification using Deep Learning".

## About The Project

The goal of this project was to explore the application of CNNs, a powerful deep learning algorithm, for a fundamental computer vision task. The model was successfully trained to recognize and classify various fashion products from grayscale images.

### Key Features
* [cite_start]**Model:** A custom-built sequential CNN architecture.
* [cite_start]**Framework:** Built with TensorFlow, a leading open-source library for AI.
* [cite_start]**Dataset:** Trained and evaluated on the Fashion MNIST dataset, which contains 70,000 images across 10 categories.
* [cite_start]**Performance:** Achieved a strong classification accuracy of 86.36% on the test set.

## Model Architecture

[cite_start]The CNN was designed with a sequential architecture consisting of the following layers:

* [cite_start]**Conv2D Layer 1:** 32 filters (3x3 kernel size) with ReLU activation, processing an input shape of (28, 28, 1).
* [cite_start]**MaxPooling2D Layer:** 2x2 pool size to reduce spatial dimensions.
* [cite_start]**Conv2D Layer 2:** 64 filters (3x3 kernel size) with ReLU activation.
* [cite_start]**MaxPooling2D Layer:** 2x2 pool size[cite: 152].
* [cite_start]**Flatten Layer:** To convert the 2D feature maps into a 1D vector.
* [cite_start]**Dense Layer:** 128 neurons with ReLU activation.
* [cite_start]**Dense Layer:** 64 neurons with ReLU activation.
* [cite_start]**Output Layer (Dense):** 10 neurons corresponding to the 10 fashion classes, using a softmax activation function to produce probabilities.

## Results

[cite_start]After training for 10 epochs, the model's performance was evaluated on the unseen test set of 10,000 images.

* [cite_start]**Final Test Accuracy:** 86.36%

### Training Performance
*(Tip: Save the accuracy graph from page 2 of your report as an image file (e.g., `accuracy_graph.png`) and add it to your repository. The line below will then display it.)*

![Training and Validation Accuracy](./accuracy_graph.png)


### Prerequisites

Make sure you have Python installed. You will also need the following libraries:
* tensorflow
* matplotlib
* numpy


