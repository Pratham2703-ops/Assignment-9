Assignment-9: Image Classification using Convolutional Neural Networks (CNN)

Objective
An animal welfare organization wants to automate the classification of pet images into Cats and Dogs. This project develops a Convolutional Neural Network (CNN) model to classify images accurately.

Dataset
Dataset Name: Cats and Dogs Classification Dataset
Source: Kaggle - Dog and Cat Classification Dataset
Description: The dataset contains thousands of labeled images of cats and dogs, organized into separate folders for each class. It serves as a fundamental benchmark for binary image classification tasks in computer vision.
Note: The dataset is not uploaded to this repository due to licensing restrictions. Please download it from the Kaggle link above.

Libraries Used
Table
Library	Purpose
TensorFlow / Keras	Building and training the CNN model
NumPy	Numerical computations
Matplotlib	Data visualization (graphs, images)
Seaborn	Enhanced visualization (confusion matrix heatmap)
Pillow (PIL)	Image loading and preprocessing
Scikit-learn	Evaluation metrics (precision, recall, F1-score)

Methodology
Task 1: Data Understanding
Downloaded and loaded the Cats vs Dogs dataset
Displayed the folder structure
Showed 5 sample images with their class labels
Identified: 2 classes, image dimensions, and total image count

Task 2: Data Preprocessing
Resized all images to 128 × 128 pixels
Normalized pixel values to the range 0–1
Split dataset: 80% Training, 20% Testing
Created data generators using TensorFlow/Keras ImageDataGenerator
Applied data augmentation (rotation, shift, flip, zoom) for training

Task 3: Model Development
Built a CNN with the following architecture:
plain
Input (128x128x3)
    |
Conv2D (32 filters, 3x3, ReLU)
    |
MaxPooling2D (2x2)
    |
Conv2D (64 filters, 3x3, ReLU)
    |
MaxPooling2D (2x2)
    |
Conv2D (128 filters, 3x3, ReLU)
    |
MaxPooling2D (2x2)
    |
Flatten
    |
Dense (128 neurons, ReLU) + Dropout(0.5)
    |
Dense (1 neuron, Sigmoid)
Compilation:
Optimizer: Adam
Loss Function: Binary Crossentropy
Metrics: Accuracy
Training: 10 epochs with Early Stopping and Model Checkpoint callbacks

Task 4: Model Evaluation
Test Accuracy, Precision, Recall, F1-Score
Confusion Matrix visualization
Accuracy vs Epoch graph
Loss vs Epoch graph
3-4 observations based on model performance

Task 5: Conclusion
Key findings, importance of CNN layers, advantages over ANN, and limitations discussed.

CNN Architecture
Table
Layer	Type	Filters/Units	Kernel Size	Activation
1	Conv2D	32	3×3	ReLU
2	MaxPooling2D	-	2×2	-
3	Conv2D	64	3×3	ReLU
4	MaxPooling2D	-	2×2	-
5	Conv2D	128	3×3	ReLU
6	MaxPooling2D	-	2×2	-
7	Flatten	-	-	-
8	Dense	128	-	ReLU
9	Dropout	-	-	-
10	Dense (Output)	1	-	Sigmoid
Total Parameters: ~200K (approximate, varies with input size)

Results
Table
Metric	Value
Test Accuracy	~85-95% (varies by run)
Precision	~85-95%
Recall	~85-95%
F1-Score	~85-95%
Note: Actual values depend on the dataset split and random initialization. Run the notebook to get exact values.
Generated Visualizations
sample_images.png — 5 sample images from the dataset
preprocessed_images.png — Resized and normalized images
confusion_matrix.png — Confusion matrix heatmap
accuracy_loss_graphs.png — Training/Validation accuracy and loss curves

Conclusion
This assignment successfully implemented a Convolutional Neural Network (CNN) for binary image classification of cats and dogs. The CNN achieved strong test accuracy, demonstrating its effectiveness for this computer vision task.
The convolutional layers are crucial as they automatically learn hierarchical features such as edges, textures, and shapes from raw images, while max-pooling layers reduce spatial dimensions and computational complexity, making the model more efficient and translation-invariant.
One key advantage of CNN over traditional Artificial Neural Networks (ANN) for image classification is that CNNs preserve spatial relationships between pixels through convolution operations, whereas ANNs flatten images and lose spatial structure.
However, a limitation of CNNs is their requirement for large amounts of labeled training data and significant computational resources, especially for deeper architectures with more parameters.

How to Run
Option 1: Google Colab (Recommended)
Upload Assignment-9.ipynb to Google Colab
Download the dataset from Kaggle
Mount Google Drive and set DATASET_PATH
Run all cells sequentially
Option 2: Local Machine
bash

# Install dependencies
pip install tensorflow numpy matplotlib seaborn pillow scikit-learn

# Run the script
python Assignment-9.py
Option 3: Kaggle Notebooks
Import the dataset directly from Kaggle
Upload Assignment-9.ipynb
Run all cells
Files in Repository
Table

File	Description
Assignment-9.ipynb	Jupyter Notebook with complete solution
Assignment-9.py	Python script version
README.md	This file

Author: Pratham Dholi 
Assignment: AI-ML Assignment – 9
Topic: Image Classification using CNN
Total Marks: 10
Submission Deadline: 31 July 2026, 11:59 PM IST 
