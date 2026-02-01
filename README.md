# 📊 Multiclass Logistic Regression Classification

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

A machine learning project that demonstrates multiclass classification using Logistic Regression, along with detailed performance evaluation using a classification report.

---

## 📌 Project Overview

This project implements a Logistic Regression classifier to predict multiple classes from a given dataset.  
Model performance is evaluated using precision, recall, F1-score, and accuracy, showing perfect classification on the test data.

---

## 📁 Project Structure

Logistic_Classification  
│  
├── Logistic_classification.ipynb  
├── classification_report.png  
└── README.md

---

## ⚙️ Technologies Used

- Python  
- NumPy  
- Pandas  
- scikit-learn  
- Jupyter Notebook  

---

## 🧠 Machine Learning Model

- Algorithm: Logistic Regression  
- Problem Type: Multiclass Classification  
- Evaluation Metric: Classification Report  

---

## 📈 Model Evaluation

The model was evaluated using classification_report from scikit-learn.

### 🔍 Classification Report Summary

| Class | Precision | Recall | F1-Score | Support |
|------|----------|--------|----------|---------|
| 0 | 1.00 | 1.00 | 1.00 | 16 |
| 1 | 1.00 | 1.00 | 1.00 | 14 |
| 2 | 1.00 | 1.00 | 1.00 | 15 |

Overall Accuracy: 1.00  
Total Samples: 45  

---

## 🖼️ Output Screenshot

Classification report generated after model evaluation:

![Classification Report](classification_report.png)

---

## 📦 Requirements

- numpy  
- pandas  
- scikit-learn  
- matplotlib  

---

## ▶️ How to Run

1. Clone the repository
```text
git clone https://github.com/btboilerplate/Logistic_Classification.git
```
2. Install required libraries
```text
pip install numpy pandas matplotlib scikit-learn
```
3. Open Logistic_classification.ipynb and run all cells sequentially

---

## 🧪 Key Observations

- Perfect precision, recall, and F1-score for all classes  
- Excellent class separability in the dataset  
- Logistic Regression performed extremely well for this multiclass problem  
- No misclassifications observed on the test data  

---

## 🚀 Future Improvements

- Test on larger and noisier datasets  
- Apply cross-validation  
- Compare with other classifiers such as SVM and Random Forest  
- Add confusion matrix visualization  

---
