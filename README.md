# Data Preparation and Baseline Model

## Breast Cancer Wisconsin Diagnostic Dataset

### 1. Project Overview

This project focuses on preparing a publicly available dataset and developing a simple Machine Learning classification model. The Breast Cancer Wisconsin Diagnostic Dataset is used to classify tumours into two categories: Malignant and Benign.

The main objective is to prepare the dataset, establish a baseline model, train a Logistic Regression model, and evaluate its performance using test data.

### 2. Project Objectives

- Load and understand a public dataset.
- Perform dataset exploration and inspection.
- Split the dataset into training and testing sets.
- Establish a trivial baseline using DummyClassifier.
- Develop a Logistic Regression classification model.
- Evaluate and compare model performance.

### 3. Dataset Information

**Dataset:** Breast Cancer Wisconsin (Diagnostic)

**Source:** Scikit-learn

**Total Records:** 569

**Total Features:** 30

**Target Classes:**
- Malignant (0)
- Benign (1)

**Missing Values:** None

**Dataset Documentation:**
https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html

### 4. Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

### 5. Machine Learning Algorithms

**DummyClassifier:**
Used as a trivial baseline model with the `most_frequent` strategy to establish a starting accuracy.

**Logistic Regression:**
Used as the actual classification model to predict whether a tumour is Malignant or Benign.

**StandardScaler:**
Used to standardize the input features before training Logistic Regression.

### 6. Project Workflow

1. Dataset collection and loading.
2. Dataset exploration and inspection.
3. Separation of input features and target variable.
4. Train-test split using an 80:20 ratio.
5. Baseline model creation using DummyClassifier.
6. Feature scaling using StandardScaler.
7. Logistic Regression model training.
8. Prediction using test data.
9. Model evaluation using accuracy, confusion matrix, and classification report.
10. Comparison of baseline and actual model performance.

### 7. Model Results

|        Model        | Accuracy |
|---------------------|---------:|
|   DummyClassifier   |  63.16%  |
| Logistic Regression |  98.25%  |

Logistic Regression achieved a 98.25% accuracy on the test dataset, outperforming the baseline model.

### 8. Evaluation Metrics

The Logistic Regression model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

The model correctly classified 112 out of 114 test records.

### 9. Project Folder Structure

data-preparation-baseline/
│
├── data/
│   └── dataset.csv
│
├── notebooks/
│   └── baseline_model.ipynb
│
├── README.md
└── requirements.txt

### 10. Installation and Setup

Clone the repository:

git clone https://github.com/TharunRajendran0103/data-preparation-baseline.git

Navigate to the project directory:

cd data-preparation-baseline

Install the required libraries:

py -m pip install -r requirements.txt

### 11. How to Run the Project

Start Jupyter Notebook:

py -m jupyter notebook

Open the following notebook:

notebooks/baseline_model.ipynb

Execute all cells from beginning to end to reproduce the dataset preparation, model training, predictions, and evaluation results.

### 12. Conclusion

The Breast Cancer Wisconsin Diagnostic Dataset was successfully prepared and used to develop a Machine Learning classification model. DummyClassifier achieved a baseline accuracy of 63.16%, while Logistic Regression achieved 98.25% test accuracy. The results demonstrate that Logistic Regression performed significantly better than the trivial baseline on the selected test dataset.

**Note:** These results are experimental and do not establish clinical diagnostic reliability. The model is intended for educational and Machine Learning demonstration purposes only.
