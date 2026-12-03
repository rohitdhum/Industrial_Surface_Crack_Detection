# Industrial Surface Crack Detection using CNN

**Author:** Rohit Dhumal

**Project Type:** Deep Learning / Computer Vision

**Technology:** Python, TensorFlow, Keras, CNN

## 1. Project Overview

Industrial Surface Crack Detection using Convolutional Neural Networks (CNN) is a deep learning project designed to classify surface images into two categories:

- **Crack:** Surface images containing cracks.
- **No Crack:** Surface images without cracks.

The project uses image preprocessing, data augmentation, a CNN architecture, and binary classification to identify cracks in industrial surfaces.

**Project status:** Source code and project documentation are available. Full model training and final model generation are pending because of local hardware performance limitations. No trained model weights or verified evaluation results are included in this repository.

## 2. Objectives

- Detect cracks in industrial surface images.
- Classify images into Crack and No Crack categories.
- Apply image preprocessing and data augmentation.
- Build a CNN-based binary classification model.
- Evaluate model performance using test data.
- Generate predictions for individual images.

# 3. Technologies Used

| Technology                            Purpose 

| Python                                Programming language 
| TensorFlow                            Deep learning framework 
| Keras                                 CNN model development 
| NumPy                                 Numerical operations 
| Matplotlib                            Image visualization and graphs 
| Scikit-learn                          Model evaluation 
| CNN                                   Image classification 

# 4. Dataset Structure

The project expects the following input dataset structure:

```text
CrackDataset/
│
├── Positive/
│   └── Images containing cracks
│
└── Negative/
    └── Images without cracks
```

The original dataset contains approximately 40,000 images across both categories.

**Note:** The dataset images are not included in this GitHub repository because of their size. Users must provide their own dataset in the specified folder structure.

# 5. Data Preprocessing

The project performs the following preprocessing operations:

- Image resizing to 128 × 128 pixels.
- Pixel normalization using a scale factor of 1/255.
- Random rotation.
- Zoom augmentation.
- Width and height shifting.
- Horizontal flipping.

## Dataset Splitting

The dataset is divided into three parts:

| Dataset                      Percentage 

| Training                     70% 
| Validation                   15% 
| Testing                      Approximately 15% 

The splitting is performed separately for both classes.

# 6. CNN Architecture

The project uses a Sequential CNN architecture.

| Layer                                Configuration 

| Conv2D                                32 filters 
| BatchNormalization                    Normalization 
| MaxPooling2D                          2 × 2 
| Conv2D                                64 filters 
| BatchNormalization                    Normalization 
| MaxPooling2D                          2 × 2 
| Conv2D                                128 filters 
| BatchNormalization                    Normalization 
| MaxPooling2D                          2 × 2 
| Conv2D                                256 filters 
| BatchNormalization                    Normalization 
| MaxPooling2D                          2 × 2 
| Flatten                               Feature conversion 
| Dense                                 256 neurons 
| Dropout                               0.5 
| Dense                                 128 neurons 
| Dropout                               0.3 
| Dense                                 1 neuron, Sigmoid 

## Model Compilation

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Evaluation Metric: Accuracy

# 7. Model Training

The current source code is configured with:

```python
IMAGE_SIZE = 128
BATCH_SIZE = 32
EPOCHS = 15
RANDOM_SEED = 42
```

The training process uses:

- EarlyStopping
- ModelCheckpoint
- ReduceLROnPlateau

These callbacks help control training, save the best validation-accuracy checkpoint, and reduce the learning rate when validation loss stops improving.

# 8. Model Evaluation

After training, the program is designed to evaluate the model using:

- Test Loss
- Test Accuracy
- Confusion Matrix
- Classification Report
- Training Accuracy Graph
- Validation Accuracy Graph
- Training Loss Graph
- Validation Loss Graph

**Evaluation status:** Actual evaluation metrics are not yet available because full training has not been completed.

# 9. Single Image Prediction

The project includes a `predict_single_image()` function.

It performs the following operations:

1. Loads an input image.
2. Resizes the image to 128 × 128.
3. Converts the image into a numerical array.
4. Normalizes pixel values.
5. Passes the image to the CNN model.
6. Produces a Crack or No Crack prediction.

# 10. Installation and Setup

## Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

## Step 2: Navigate to the Project Folder

```bash
cd Industrial_Surface_Crack_Detection
```

## Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

## Step 4: Activate the Environment

Windows:

```bash
venv\Scripts\activate
```

## Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

## Step 6: Add the Dataset

Place the images into:

```text
CrackDataset/Positive/...
CrackDataset/Negative/...
```

## Step 7: Run the Python Program

```bash
python Industrial_Surface_Crack_Detection.py
```

**Note:** Replace the Python filename in this command with your actual source filename if necessary.

# 11. Expected Output Files

The source code is configured to generate these files after successful training:

```text
Best_Crack_Detection_Model.keras
Final_Crack_Detection_Model.keras
```

These files are generated during model training and are not included in this repository.

# 12. Current Project Status

| Component | Status |
|---|---|
| Python source code | Available |
| CNN architecture | Implemented |
| Image preprocessing | Implemented |
| Data augmentation | Implemented |
| Dataset splitting | Implemented |
| Training callbacks | Implemented |
| Model training | Pending full execution |
| Trained model files | Not available |
| Evaluation metrics | Pending |
| Single-image prediction | Implemented in source code; requires a trained model |

# 13. Future Enhancements

- Complete model training using a suitable GPU environment.
- Improve classification performance through experimentation.
- Develop a Streamlit-based web application.
- Add real-time image upload and crack prediction.
- Explore transfer learning using pretrained CNN architectures.
- Deploy the completed application online.

# 14. Author

**Rohit Dhumal**

Industrial Surface Crack Detection using CNN

GitHub: github.com/rohitdhum

---

**Disclaimer:** This repository currently contains the project implementation and documentation. Trained model weights and measured performance results will be added after successful model training and evaluation.