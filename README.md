# CNN for Fashion MNIST Image Classification

[cite_start]This project is an implementation of a Convolutional Neural Network (CNN) designed for image classification[cite: 83]. [cite_start]The model is built using TensorFlow and trained on the popular Fashion MNIST dataset to categorize different fashion items. [cite_start]The project achieved a final test accuracy of **86.36%**[cite: 175].

[cite_start]This repository contains the source code and documentation from the university project report, "Image Classification using Deep Learning"[cite: 83].

## About The Project

[cite_start]The goal of this project was to explore the application of CNNs, a powerful deep learning algorithm, for a fundamental computer vision task[cite: 86, 87]. [cite_start]The model was successfully trained to recognize and classify various fashion products from grayscale images[cite: 103, 144].

### Key Features
* [cite_start]**Model:** A custom-built sequential CNN architecture[cite: 147].
* [cite_start]**Framework:** Built with TensorFlow, a leading open-source library for AI[cite: 139].
* [cite_start]**Dataset:** Trained and evaluated on the Fashion MNIST dataset, which contains 70,000 images across 10 categories[cite: 102, 103].
* [cite_start]**Performance:** Achieved a strong classification accuracy of 86.36% on the test set[cite: 175].

## Model Architecture

[cite_start]The CNN was designed with a sequential architecture consisting of the following layers[cite: 147, 148]:

* [cite_start]**Conv2D Layer 1:** 32 filters (3x3 kernel size) with ReLU activation, processing an input shape of (28, 28, 1)[cite: 149].
* [cite_start]**MaxPooling2D Layer:** 2x2 pool size to reduce spatial dimensions[cite: 151].
* [cite_start]**Conv2D Layer 2:** 64 filters (3x3 kernel size) with ReLU activation[cite: 152].
* [cite_start]**MaxPooling2D Layer:** 2x2 pool size[cite: 152].
* [cite_start]**Flatten Layer:** To convert the 2D feature maps into a 1D vector[cite: 153].
* [cite_start]**Dense Layer:** 128 neurons with ReLU activation[cite: 155, 156].
* [cite_start]**Dense Layer:** 64 neurons with ReLU activation[cite: 156].
* [cite_start]**Output Layer (Dense):** 10 neurons corresponding to the 10 fashion classes, using a softmax activation function to produce probabilities[cite: 158, 159].

## Results

[cite_start]After training for 10 epochs, the model's performance was evaluated on the unseen test set of 10,000 images[cite: 145, 169].

* [cite_start]**Final Test Accuracy:** 86.36% [cite: 175]

### Training Performance
*(Tip: Save the accuracy graph from page 2 of your report as an image file (e.g., `accuracy_graph.png`) and add it to your repository. The line below will then display it.)*

![Training and Validation Accuracy](./accuracy_graph.png)

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

Make sure you have Python installed. You will also need the following libraries:
* tensorflow
* matplotlib
* numpy

### Installation

1.  Clone the repo:
    ```sh
    git clone [https://github.com/your_username/your_repository_name.git](https://github.com/your_username/your_repository_name.git)
    ```
2.  Install the required packages. It's recommended to do this in a virtual environment.
    ```sh
    pip install tensorflow matplotlib numpy
    ```

### Usage

Run the main Python script to train the model and see the evaluation results.
```sh
python main.py
