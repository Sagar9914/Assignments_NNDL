# 🧠 ANN Classification Project (Titanic Dataset)

## 📌 Project Overview

This project implements an **Artificial Neural Network (ANN)** using **PyTorch** to solve a **classification problem**.

The goal is to predict whether a passenger survived or not based on different features.

---

## 📂 Dataset

* Dataset: Titanic Dataset
* Source: Kaggle
* Link: https://www.kaggle.com/datasets/yasserh/titanic-dataset

---

## ⚙️ Technologies Used

* Python
* PyTorch
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## 🔍 Steps Performed

1. Data Collection
2. Data Preprocessing

   * Handling missing values
   * Encoding categorical variables
3. Feature Scaling
4. Train-Test Split
5. Building ANN Model
6. Training the Model
7. Model Evaluation
8. Hyperparameter Tuning

---

## 🧠 Model Architecture

* Input Layer
* Hidden Layer (ReLU activation)
* Hidden Layer (ReLU activation)
* Output Layer (Sigmoid activation)

---

## 📈 Evaluation Metric

* Accuracy

---

## 🔁 Hyperparameter Tuning

### Parameters Tested:

* Learning Rate (0.1, 0.01, 0.001)
* Epochs (10, 50, 100)
* Hidden Neurons (8, 16, 32)

### Observations:

* Learning rate 0.01 gave best accuracy
* Increasing epochs improved performance initially
* Too many neurons caused overfitting

---

## 📊 Results

* Model achieved good classification accuracy
* ANN successfully learned patterns in data

---

## 📁 Project Structure

```
classification/
│
├── Titanic-Dataset.csv
├── classification.ipynb
├── README.md
```

---

## 🎯 Conclusion

This project demonstrates how ANN can be used for classification problems. Proper preprocessing and tuning significantly improve performance.

---

## 👤 Author

* Name: Sagar
* Roll No. : 2301010312
* Course: B.Tech CSE
* Semester: 6
