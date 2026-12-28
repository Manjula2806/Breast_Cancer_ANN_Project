# BREAST CANCER CLASSIFICATION USING ARTIFICIAL NEURAL NETWORKS (ANN)

**Project Assigned By:** Niranjani  
**Submission Date:** 28 December 2026---

## 1. ABSTRACT

Breast cancer classification is an important application of machine learning in healthcare. This project develops an Artificial Neural Network (ANN) model to classify breast tumors into two categories: Malignant (Cancerous) and Benign (Non-cancerous).

The Breast Cancer Wisconsin Diagnostic Dataset from Scikit-learn is used for this project. It contains 569 records with 30 numerical features related to cell nucleus measurements.

The dataset is preprocessed using StandardScaler and divided into training and testing datasets. An Artificial Neural Network is developed using TensorFlow and Keras. The model is trained using the Adam optimizer and Binary Crossentropy loss function.

The performance of the model is evaluated using accuracy, precision, recall, F1-score and confusion matrix.

## 2. INTRODUCTION

Breast cancer is a disease in which abnormal cells develop in breast tissue. Early identification and classification are important in medical research.

Machine learning techniques can analyze numerical data and identify patterns. Artificial Neural Networks are computational models inspired by the learning process of biological neural networks.

In this project, an ANN model is developed to classify breast tumor measurements into Malignant and Benign categories.

## 3. OBJECTIVES

- To understand the Breast Cancer Wisconsin Diagnostic Dataset.
- To perform data exploration and preprocessing.
- To apply feature scaling using StandardScaler.
- To develop an Artificial Neural Network using TensorFlow.
- To train the model using training data.
- To classify tumors into two categories.
- To evaluate model performance using different metrics.
- To visualize training and validation accuracy.

## 4. SOFTWARE AND TECHNOLOGIES USED

- Programming Language: Python
- Platform: Google Colab
- Deep Learning Framework: TensorFlow
- Neural Network API: Keras
- Data Processing: Pandas and NumPy
- Data Visualization: Matplotlib
- Machine Learning Library: Scikit-learn

## 5. DATASET DESCRIPTION

The Breast Cancer Wisconsin Diagnostic Dataset is obtained using the `load_breast_cancer()` function from Scikit-learn.

Dataset details:

| Description | Value |
|---|---:|
| Total Records | 569 |
| Input Features | 30 |
| Output Classes | 2 |
| Malignant Records | 212 |
| Benign Records | 357 |

The dataset contains measurements such as:

- Mean Radius
- Mean Texture
- Mean Perimeter
- Mean Area
- Mean Smoothness
- Mean Compactness
- Mean Concavity
- Mean Symmetry

The target classes are:

- 0 – Malignant
- 1 – Benign

## 6. DATA EXPLORATION

Data exploration is performed to understand the dataset before model development.

The following operations are performed:

1. Display the first five records.
2. Check dataset dimensions.
3. Display all feature names.
4. Count the target classes.
5. Understand the input and output variables.

The dataset contains 569 records and 30 input features.

## 7. DATA PREPROCESSING

Data preprocessing prepares the dataset for ANN training.

### 7.1 Train-Test Splitting

The dataset is divided into:

- 80% Training Data – 455 records.
- 20% Testing Data – 114 records.

### 7.2 Feature Scaling

StandardScaler is used to standardize the input features.

The scaler is fitted only on training data and then applied to testing data to prevent data leakage.

## 8. ANN MODEL DEVELOPMENT

An Artificial Neural Network is developed using TensorFlow and Keras.

### Model Architecture

| Layer | Neurons | Activation Function |
|---|---:|---|
| Input Layer | 30 | None |
| Hidden Layer 1 | 16 | ReLU |
| Hidden Layer 2 | 8 | ReLU |
| Output Layer | 1 | Sigmoid |

The ReLU activation function is used in the hidden layers. The Sigmoid activation function is used in the output layer to generate a probability for binary classification.

## 9. MODEL COMPILATION AND TRAINING

The ANN model is compiled using the following configuration:

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Loss Function | Binary Crossentropy |
| Evaluation Metric | Accuracy |
| Epochs | 30 |
| Batch Size | 16 |
| Validation Split | 20% |

The model is trained using the training dataset. Validation data is used to monitor the model's performance during training.

## 10. MODEL EVALUATION

The trained model is evaluated using the testing dataset.

The following evaluation methods are used:

- Testing Accuracy
- Testing Loss
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-score

The model generates prediction probabilities and converts them into binary classes using a threshold of 0.5.

## 11. MODEL PERFORMANCE RESULTS

### Previous Training Results

| Evaluation Metric | Performance |
|---|---:|
| Training Accuracy | 99.18% |
| Validation Accuracy | 95.60% |
| Testing Accuracy | 96.49% |
| Testing Loss | 0.07399 |

The model achieved 96.49% testing accuracy in the previous training run.

These results indicate that the ANN model learned useful patterns from the dataset and performed well on the testing samples.

*Note: These are the previously obtained results. Replace them with the latest results if they changed during retraining.*

## 12. PERFORMANCE ANALYSIS

The model performance is analyzed using the following metrics:

**Accuracy:** Measures the overall proportion of correct predictions.

**Precision:** Measures the proportion of positive predictions that are correct.

**Recall:** Measures the proportion of actual positive samples correctly identified.

**F1-score:** Represents the harmonic mean of precision and recall.

**Confusion Matrix:** Displays correct and incorrect classifications for both categories.

The actual confusion matrix and classification report values should be included from the Google Colab outputs.

## 13. VISUALIZATION

Two graphs are generated using Matplotlib.

### 13.1 Training and Validation Accuracy

This graph displays training accuracy and validation accuracy across 30 epochs.

It helps understand how the model learns during training.

### 13.2 Training and Validation Loss

This graph displays training loss and validation loss across 30 epochs.

It helps analyze the model's learning performance and identify possible overfitting.

**Insert the two graphs generated in Google Colab in this section.**

## 14. CONCLUSION

In this project, an Artificial Neural Network was successfully developed to classify breast tumors into Malignant and Benign categories using the Breast Cancer Wisconsin Diagnostic Dataset.

The dataset was explored, preprocessed and standardized before training. An ANN model containing two hidden layers with 16 and 8 neurons was developed using TensorFlow and Keras.

The model was trained using the Adam optimizer and Binary Crossentropy loss function. Its performance was evaluated using testing accuracy, precision, recall, F1-score and confusion matrix.

The previous model achieved 96.49% testing accuracy.

This project provided practical knowledge of data preprocessing, neural network architecture, model training, prediction and performance evaluation.

The model is intended for educational purposes and should not be used for actual medical diagnosis.

## 15. FUTURE ENHANCEMENT

- Experiment with different neural network architectures.
- Improve model performance through hyperparameter tuning.
- Test the model using independent datasets.
- Develop a user-friendly interface for educational demonstrations.
- Conduct independent clinical validation before considering any medical application.

## 16. REFERENCES

1. Scikit-learn Documentation – Breast Cancer Wisconsin Dataset.
2. TensorFlow Documentation – Neural Network Models.
3. Keras Documentation – Sequential Model and Dense Layers.
4. NumPy Documentation.
5. Pandas Documentation.
6. Matplotlib Documentation.
