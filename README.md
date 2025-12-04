# Simpsons-Character-Recognition-

Simpsons Character Recognition

This project is a face recognition model trained to recognize characters from the TV show The Simpsons. The model uses deep learning techniques to identify characters based on images from the Simpsons dataset.


you can find the dataset here: https://www.kaggle.com/datasets/alexattia/the-simpsons-characters-dataset

Features:

Character Identification: The model is trained to identify 30+ characters from the Simpsons universe.

Data Preprocessing: The dataset consists of character images organized in directories. The preprocessing pipeline handles image resizing, grayscale conversion, and data augmentation.

Model Training: The model uses Convolutional Neural Networks (CNN) for feature extraction, and the Canaro library for model building and training.

Optimizers: The model uses SGD optimizer with momentum and learning rate decay.

Learning Rate Scheduler: The learning rate is adjusted dynamically using a custom learning rate schedule from the Canaro library.

Real-time Performance: After training, the model can be used for real-time character recognition.

Getting Started
1. Install Required Libraries:

Ensure that you have the required libraries installed:

tensorflow

canaro

caer

opencv

matplotlib

You can install the required dependencies via pip or conda:

pip install tensorflow canaro caer opencv matplotlib

2. Dataset:

The dataset is structured with each character in a separate folder. Ensure that the images are correctly placed in the corresponding directories under simpsons_dataset.

3. Training:

Run the notebook to start the training process. The model will preprocess the dataset, train on the images, and output the trained model.

The final model is saved as face_trained.yml, and the training data is saved as features.npy and labels.npy.

4. Usage:

After training, the model can be loaded to predict character identities from images. The following is an example of how to use the trained model:

from tensorflow.keras.models import load_model
import cv2

# Load the trained model
model = load_model('face_trained.yml')

# Test the model with a new image
img = cv2.imread('path_to_image')
predicted_label = model.predict(img)
print("Predicted Character: ", predicted_label)

Results:

The model is able to predict characters such as:

Homer Simpson

Lisa Simpson

Bart Simpson

Krusty the Clown

Moe Szyslak

And many more...
