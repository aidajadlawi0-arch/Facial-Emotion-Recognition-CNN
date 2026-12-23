# 😊 Facial Emotion Recognition Using CNN From Scratch

## 📌 Project Overview

This project focuses on **Facial Emotion Recognition (FER)** using Deep Learning and Convolutional Neural Networks (CNNs).

A CNN architecture is developed **from scratch using PyTorch** and trained on the FER2013 dataset available on Kaggle.

The objective is to automatically recognize human facial expressions and classify facial images into seven different emotion categories.

The model learns spatial and visual features directly from facial images without relying on pre-trained CNN architectures.

## 🎯 Project Objectives

- Build a Convolutional Neural Network from scratch.
- Train a deep learning model for facial emotion classification.
- Preprocess and analyze the FER2013 dataset.
- Evaluate model performance using classification metrics.
- Visualize training and validation accuracy and loss.
- Analyze classification results using a confusion matrix.

## 📂 Dataset: FER2013

The project uses the **FER2013 (Facial Expression Recognition 2013)** dataset from Kaggle.

Dataset link:

https://www.kaggle.com/datasets/msambare/fer2013

### Dataset Characteristics

| Parameter | Description |
|---|---|
| Dataset | FER2013 |
| Image size | 48 × 48 pixels |
| Color format | Grayscale |
| Number of classes | 7 |
| Task | Multiclass classification |
| Framework | PyTorch |

### Emotion Categories

The model classifies facial expressions into seven categories:

1. Angry
2. Disgust
3. Fear
4. Happy
5. Sad
6. Surprise
7. Neutral

## 🧠 CNN Architecture From Scratch

A custom Convolutional Neural Network is implemented using PyTorch.

The architecture consists of:

- Convolutional layers for feature extraction.
- ReLU activation functions for non-linearity.
- Max Pooling layers for spatial dimensionality reduction.
- Dropout layers to reduce overfitting.
- Fully Connected layers for classification.
- Softmax-based class probability interpretation.

The network takes 48 × 48 grayscale facial images as input and predicts one of the seven emotion classes.

**No pre-trained model is used in the CNN from-scratch approach.**

## ⚙️ Model Training Configuration

| Parameter | Value |
|---|---|
| Input image size | 48 × 48 |
| Input channels | 1 |
| Number of classes | 7 |
| Batch size | 64 |
| Number of epochs | 60 |
| Learning rate | 0.001 |
| Optimizer | Adam |
| Loss function | Cross-Entropy Loss |
| Framework | PyTorch |
| Execution environment | Google Colab |

## 🛠️ Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Kaggle API
- Google Colab

## 🚀 Project Workflow

The project follows these main steps:

### 1. Dataset Preparation
- Download FER2013 from Kaggle.
- Load training and testing images.
- Organize images according to emotion classes.

### 2. Data Preprocessing
- Resize images to 48 × 48 pixels.
- Convert images into grayscale tensors.
- Normalize pixel values.
- Apply data augmentation when appropriate.

### 3. CNN Model Development
- Design a custom CNN architecture.
- Define convolutional and fully connected layers.
- Configure the optimizer and loss function.

### 4. Model Training
- Train the CNN using the training dataset.
- Monitor training and validation loss.
- Track accuracy over multiple epochs.
- Use GPU acceleration when available.

### 5. Model Evaluation
Evaluate the trained model using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 6. Visualization
Generate visualizations to analyze model performance:

- Training and validation accuracy curves.
- Training and validation loss curves.
- Confusion matrix.
- Sample facial emotion predictions.

## 📊 Results and Evaluation

The model is evaluated on the FER2013 test dataset.

The evaluation includes:

- Overall classification accuracy.
- Performance for each emotion category.
- Confusion matrix to identify classification errors.
- Comparison between training and validation performance.

*Actual evaluation metrics and training results can be added here after running the experiments.*

## 📁 Project Structure

```text
Facial-Emotion-Recognition-CNN/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   └── FER2013_CNN_From_Scratch.ipynb
│
├── src/
│   ├── model.py
│   ├── train.py
│   ├── evaluate.py
│   └── preprocessing.py
│
├── results/
│   ├── accuracy_curve.png
│   ├── loss_curve.png
│   └── confusion_matrix.png
│
└── models/
    └── emotion_model_final2.h5
```

*Adapt this structure to match the actual files in your repository.*

## 💻 Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/aidajadlawi0-arch/Facial-Emotion-Recognition-CNN.git
cd Facial-Emotion-Recognition-CNN
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

Download FER2013 from Kaggle and prepare the dataset according to the notebook or preprocessing scripts.

### 4. Run the training

Open the notebook in Google Colab or Jupyter Notebook and execute the training pipeline.

For Google Colab, a GPU runtime is recommended.

## 🔬 Future Improvements

- Improve classification performance through hyperparameter tuning.
- Experiment with different CNN architectures.
- Apply data augmentation techniques.
- Compare CNN from scratch with transfer learning approaches.
- Develop a real-time facial emotion recognition application using a webcam.

## 👩‍💻 Author

Developed as a Deep Learning and Computer Vision project.

**Domain:** Artificial Intelligence / Deep Learning  
**Task:** Facial Emotion Recognition  
**Architecture:** CNN From Scratch  
**Dataset:** FER2013  
**Framework:** PyTorch

---

*This project is intended for research and educational purposes. Facial expression classification does not reliably determine a person's internal emotional state.*