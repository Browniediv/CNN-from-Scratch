# 👕 Fashion MNIST — CNN From Scratch

A Convolutional Neural Network (CNN) implemented from scratch using **Python and NumPy** for image classification on the Fashion MNIST dataset.

The project demonstrates the mathematical foundations and internal mechanisms of deep learning by manually implementing convolution, pooling, forward propagation, backpropagation, and gradient-based parameter updates without relying on deep learning frameworks for model implementation.

## 📌 Project Overview

The primary objective of this project is to understand how Convolutional Neural Networks operate at a fundamental level by building and training a CNN from scratch.

Instead of using predefined neural network layers from TensorFlow or PyTorch, the core CNN operations are implemented manually using NumPy.

## ✨ Key Features

- Custom convolution layer
- Max pooling layer
- Flatten layer
- Fully connected neural network
- Manual forward propagation
- Manual backward propagation
- Gradient-based parameter optimization
- Multi-class image classification
- Model training and performance evaluation

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Numerical computations and CNN implementation |
| Matplotlib | Data and result visualization |
| Keras | Fashion MNIST integration |
| Scikit-learn | Model performance evaluation |
| tqdm | Training progress monitoring |
| Google Colab | Notebook execution environment |

## 📊 Dataset — Fashion MNIST

Fashion MNIST is a benchmark dataset consisting of grayscale images of clothing and fashion accessories.

| Parameter | Specification |
|---|---|
| Total Images | 70,000 |
| Training Images | 60,000 |
| Testing Images | 10,000 |
| Image Dimensions | 28 × 28 pixels |
| Color Channels | 1 (Grayscale) |
| Number of Classes | 10 |

### Classification Categories

| Label | Category |
|---|---|
| 0 | T-shirt / Top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle Boot |

## 🧠 CNN Architecture

```
Input Image (28 × 28)
         │
         ▼
  Convolution Layer
         │
         ▼
   Max Pooling Layer
         │
         ▼
     Flatten Layer
         │
         ▼
 Fully Connected Network
         │
         ▼
 Classification Output
      (10 Classes)
```

## ⚙️ Training Workflow

1. Load and preprocess the Fashion MNIST dataset.
2. Initialize network parameters.
3. Perform forward propagation.
4. Calculate prediction errors.
5. Perform backward propagation to compute gradients.
6. Update network parameters using gradient descent.
7. Evaluate the trained model on the test dataset.

## 📈 Model Performance

| Metric | Result |
|---|---|
| Dataset | Fashion MNIST |
| Task | Multi-class image classification |
| Implementation | CNN from scratch using NumPy |
| Test Accuracy | Approximately 80%+ |

The model demonstrates that a manually implemented CNN can achieve meaningful classification performance without relying on predefined deep learning layers.

## 📁 Project Structure

```
cnn-from-scratch/
├── PES1PG25CS024_cnn_from_scratch.ipynb
├── requirements.txt
└── README.md
```

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/cnn-from-scratch.git
```

### 2. Navigate to the Project Directory

```bash
cd cnn-from-scratch
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `PES1PG25CS024_cnn_from_scratch.ipynb` and execute all cells sequentially.

Alternatively, upload the notebook to [Google Colab](https://colab.research.google.com/) and run it directly.

## 📚 Concepts Covered

- Convolutional Neural Networks
- Image classification and feature extraction
- Convolution and pooling operations
- Neural network forward propagation
- Backpropagation and gradient computation
- Gradient descent optimization
- Model training and evaluation
- Mathematical foundations of deep learning

## 🔮 Future Enhancements

- Implement dropout and batch normalization.
- Improve computational efficiency through vectorization.
- Experiment with deeper CNN architectures.
- Visualize learned filters and feature maps.
- Implement additional optimization algorithms.
- Refactor the notebook into modular Python files.
- Deploy an interactive prediction interface using Streamlit.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome. Feel free to fork the repository and submit a pull request.

## 👨‍💻 Author

**Div**

---

*Built from scratch to understand deep learning beyond high-level frameworks.*
