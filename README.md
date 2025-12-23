# 🩺 Diabetes Prediction System using Machine Learning

This project is a **Diabetes Prediction Tool** built using **Python** and **Machine Learning** techniques.  
It predicts whether a person is diabetic or not based on medical input features.

The model is trained on the **PIMA Indians Diabetes Dataset** and uses a **Support Vector Machine (SVM)** classifier.

---

## 📌 Project Overview

- Dataset: PIMA Indians Diabetes Dataset
- Algorithm Used: Support Vector Machine (SVM – Linear Kernel)
- Task: Binary Classification  
  - `0` → Non-Diabetic  
  - `1` → Diabetic
- Input: Medical parameters of a person
- Output: Diabetes prediction

---

## ⚙️ Technologies & Libraries Used

- Python 🐍
- NumPy
- Pandas
- Scikit-learn
- Google Colab / Jupyter Notebook

---

## 🧠 Machine Learning Workflow

1. **Data Collection**
   - Loaded the dataset using Pandas

2. **Data Analysis**
   - Checked shape, statistical measures, and class distribution

3. **Data Preprocessing**
   - Feature scaling using `StandardScaler`
   - Separated features and labels

4. **Train-Test Split**
   - 80% Training data
   - 20% Testing data
   - Stratified split to maintain class balance

5. **Model Training**
   - Trained an SVM classifier with a linear kernel

6. **Model Evaluation**
   - Evaluated accuracy on both training and test data

7. **Prediction System**
   - Accepts new user input and predicts diabetes status

---

## 📊 Input Features

The model uses the following medical parameters:

1. Pregnancies
2. Glucose Level
3. Blood Pressure
4. Skin Thickness
5. Insulin
6. BMI
7. Diabetes Pedigree Function
8. Age

---

## ✅ Sample Output

```text
The person is diabetic
