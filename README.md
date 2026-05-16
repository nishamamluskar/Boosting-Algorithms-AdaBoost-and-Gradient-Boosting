# Boosting Algorithms in Machine Learning

This project demonstrates the implementation of two popular ensemble boosting techniques:

- AdaBoost Classifier
- Gradient Boosting Classifier

The models are implemented using Scikit-learn on:
- Iris Dataset
- Titanic Dataset

The project includes data preprocessing, model training, evaluation, and performance analysis.

---

## 📌 Project Overview

Boosting is an ensemble learning technique that combines multiple weak learners to create a strong predictive model.

This project covers:
- AdaBoost implementation on the Iris dataset
- Gradient Boosting implementation on the Titanic dataset
- Accuracy evaluation
- Learning rate experimentation
- Confusion matrix and classification report analysis

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Google Colab

---

## 📂 Datasets Used

### 1. Iris Dataset
Used for AdaBoost Classification.

Features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target:
- Iris flower species

### 2. Titanic Dataset
Used for Gradient Boosting Classification.

Features used after preprocessing:
- PassengerId
- Pclass
- Sex
- Fare

Target:
- Survival Prediction

---

## ⚙️ Workflow

### AdaBoost Implementation
- Load Iris dataset
- Split data into training and testing sets
- Train AdaBoostClassifier
- Predict test samples
- Evaluate accuracy

### Gradient Boosting Implementation
- Load Titanic dataset
- Perform preprocessing and feature selection
- Encode categorical variables
- Train GradientBoostingClassifier
- Experiment with different learning rates
- Evaluate using:
  - Accuracy Score
  - Confusion Matrix
  - Classification Report

---

## 📊 Results

### AdaBoost Accuracy
- Accuracy: **95.5%**

### Gradient Boosting
Different learning rates were tested to compare training and validation accuracy.

Best observed validation accuracy:
- Around **79%**

---

## 📈 Future Improvements

- Add XGBoost and LightGBM
- Perform hyperparameter tuning
- Compare multiple ensemble techniques
- Add visualization dashboards

---

## 👩‍💻 Author

Nisha Mamluskar

---

## 📜 License

This project is open-source and available under the MIT License.
