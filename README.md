Handwritten Digit Classification with Hyperparameter Tuning (MNIST)

This project is a deep learning model built to classify handwritten digits (0–9) using the MNIST dataset. It demonstrates the full machine learning workflow, including data preprocessing, neural network design, and automated hyperparameter tuning.

Project Overview

The goal of this project is to build and optimize a neural network that accurately recognizes handwritten digits. The model is trained on the MNIST dataset, which contains 28×28 grayscale images of digits.

To improve performance, Keras Tuner is used to automatically search for the best combination of hyperparameters such as the number of neurons and learning rate.

Key Steps
Data Loading: Imported the MNIST dataset from TensorFlow
Data Preprocessing:
- Normalized pixel values (0–255 → 0–1)
- Reshaped images from 28×28 into 784-dimensional vectors
Model Building:
- Designed a feedforward neural network using Dense layers
- Used ReLU activation for hidden layers
- Used Softmax activation for multi-class classification (10 digits)
Optimization:
- Applied Adam optimizer
- Used sparse categorical cross-entropy loss function
Hyperparameter Tuning:
- Used Keras Tuner (Random Search)
Tuned:
- Number of neurons (units: 32–512)
- Learning rate (0.001, 0.01, 0.1)
Model Evaluation:
- Trained and validated on MNIST test data
- Selected best-performing model based on validation accuracy
Technologies Used:
- Python
- TensorFlow / Keras
- Keras Tuner
- NumPy
- Matplotlib
Key Outcome
- Built a neural network capable of accurately classifying handwritten digits
- Improved model performance through automated hyperparameter tuning
- Gained hands-on experience in deep learning model optimization and experimentation
Skills Demonstrated:
- Deep Learning (Neural Networks)
- Model Optimization
- Hyperparameter Tuning
- Data Preprocessing
- Model Evaluation
- Python Programming
Add Convolutional Neural Networks (CNNs) for higher accuracy
Deploy model using Flask or Streamlit
Visualize predictions in a web app
