# PyTorch_Project_1-MNIST-Digit-Classification

--Overview--
This project implements a handwritten digit classification model using PyTorch. The model is trained on the MNIST dataset and evaluates its performance on the test dataset. After training, the model is saved and used to predict a sample test image.

--Dataset--
MNIST Dataset
60,000 training images
10,000 test images
Grayscale images (28 × 28 pixels)
10 classes (digits 0–9)
The dataset is automatically downloaded using torchvision.datasets.MNIST.

--Model Architecture--
The model is built using torch.nn.Module and consists of:
Input layer: 28 × 28 = 784 features
Fully Connected Layer (784 → 128)
ReLU Activation
Fully Connected Layer (128 → 64)
ReLU Activation
Output Layer (64 → 10)
Loss Function: CrossEntropyLoss
Optimizer: Adam (learning rate = 0.001)
Epochs: 5

--Project Workflow--
Import required libraries
Load MNIST dataset
Apply tensor transformation
Create DataLoader for training and testing
Define neural network model
Train the model for 5 epochs
Evaluate model accuracy on test dataset
Save trained model as mnist_model.pth
Predict a sample test image and display result
