✋ Hand Gesture Recognition using Deep Learning

This project implements a Hand Gesture Recognition Model using a Convolutional Neural Network (CNN) trained on the LeapGestRecog dataset. The model identifies and classifies different hand gestures, enabling intuitive gesture-based control and human–computer interaction.

📌 Project Overview

The goal of this project is to classify 10 different hand gestures from grayscale images. Each gesture has multiple samples captured under varying conditions, making it suitable for gesture-based ML applications.

📂 Dataset

LeapGestRecog Dataset (Kaggle)
Link: https://www.kaggle.com/gti-upm/leapgestrecog

The dataset contains:

20,000 images

10 gesture classes

10 subjects × 10 gestures × 2 hands

All images are grayscale, resolution 320×240

🧠 Model Architecture

A Convolutional Neural Network (CNN) with:

Conv2D + MaxPooling layers

Flatten + Dense layers

Softmax output for 10-class classification

Dropout for regularization

🛠️ Technologies Used

Python

TensorFlow / Keras

NumPy

OpenCV

Matplotlib

🚀 Steps Performed

Loaded and explored the dataset

Preprocessed images (resize, grayscale, normalization)

Encoded gesture labels

Split into training and testing sets

Built and trained a CNN model

Evaluated accuracy

Visualized training performance

📊 Results

Achieved high accuracy on gesture classification

Model successfully distinguishes between all 10 gesture categories

📁 Files Included

gesture_recognition.ipynb – Complete notebook

README.md – Project details

requirements.txt – Dependencies

⭐ How to Use

Upload dataset to Colab

Open the notebook

Run cells to train the model

Modify or extend the model as needed