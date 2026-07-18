# MNIST Digit Classification — Deep Neural Network

![Python](https://img.shields.io/badge/Python-3.11-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A feedforward deep neural network built with TensorFlow/Keras to classify handwritten digits (0-9) from the classic **MNIST** dataset — often called the "Hello World" of deep learning.

## 📌 Project Summary

| | |
|---|---|
| **Problem type** | Multi-class image classification (10 classes) |
| **Dataset** | [MNIST](http://yann.lecun.com/exdb/mnist/) — 70,000 handwritten digit images (28x28 grayscale) |
| **Architecture** | Flatten → Dense(100, ReLU) → Dense(100, ReLU) → Dense(10, Softmax) |
| **Framework** | TensorFlow / Keras |
| **Result** | **~97.5% test accuracy** after 5 epochs |

## 🧠 Why This Project

MNIST is a deliberately simple, clean dataset that makes it possible to focus on the full deep learning workflow — data preprocessing, model design, training, and evaluation — without getting bogged down in messy real-world data issues. It's a foundational project that demonstrates core neural network concepts before moving on to more advanced architectures like CNNs.

## ⚙️ How It Works

1. **Load & split data** — MNIST is loaded via `tensorflow_datasets`, then 10% of the training set is carved out as a validation set.
2. **Preprocess** — Pixel values are scaled from `[0, 255]` to `[0, 1]`, and the training data is shuffled and batched.
3. **Build the model** — A simple fully-connected network with two ReLU hidden layers and a softmax output layer.
4. **Train** — The model is trained for 5 epochs using the Adam optimizer and sparse categorical cross-entropy loss, with validation accuracy/loss tracked after every epoch.
5. **Evaluate** — Final performance is measured on a completely held-out test set.

## 📊 Results

The model reaches:
- **~98.2%** training accuracy
- **~98.0%** validation accuracy
- **~97.5%** test accuracy

Given the model uses no convolutional layers, this is a strong baseline result — the notebook also outlines how a CNN could realistically push accuracy above 99%.

## 🚀 Getting Started

### Prerequisites
```bash
pip install tensorflow tensorflow-datasets numpy matplotlib jupyter
```

### Run the notebook
```bash
jupyter notebook Mnist_classification.ipynb
```

The first run will automatically download the MNIST dataset (~11MB) via `tensorflow_datasets`.

## 📁 Repository Structure
```
├── Mnist_classification.ipynb   # Main notebook: data prep, model, training, evaluation
└── README.md                    # Project overview (this file)
```

## 🔭 Future Improvements
- Swap the fully-connected architecture for a **CNN** to better exploit the spatial structure of the images
- Add **Dropout** or L2 regularization
- Add an **early stopping** callback instead of a fixed epoch count
- Experiment with hyperparameter tuning (layer width/depth, batch size, learning rate)

## 👤 Author

**Mangaliso Maduna**
Full-Stack Developer & Data Scientist
[GitHub](https://github.com/Mangaliso-Maduna)
