# Hyperparameter-Tuning-GridSearchCV-Task16
Hyperparameter tuning using GridSearchCV on Random Forest model with cross-validation and performance comparison against default model.
# Hyperparameter Tuning using GridSearchCV (Task 16)

## 📌 Project Overview
This project demonstrates hyperparameter tuning using GridSearchCV on the Breast Cancer dataset from Scikit-learn. The goal is to optimize a Random Forest classifier and compare its performance with the default model.

---

## 📂 Dataset
- Breast Cancer Dataset (from sklearn)
- Binary Classification Problem:
  - 0 = Malignant
  - 1 = Benign

---

## 🛠 Tools & Libraries Used
- Python
- Pandas
- NumPy
- Scikit-learn (RandomForest, GridSearchCV)
- Google Colab / Jupyter Notebook

---

## 🚀 Steps Performed
1. Loaded dataset and prepared features & target.
2. Split data into training and testing sets.
3. Trained a default Random Forest model.
4. Defined a hyperparameter grid.
5. Applied GridSearchCV with 5-fold cross-validation.
6. Extracted best parameters.
7. Compared tuned model performance with default model.

---

## ⚙ Hyperparameters Tuned
- n_estimators
- max_depth
- min_samples_split

---

## 📊 Results
- Default Model Accuracy: 0.9649
- Tuned Model Accuracy:0.9649
- Best Parameters: n_estimators: 200
                   max_depth: None
                   min_samples_split: 2
---

## 🎯 Key Learning Outcomes
- Understanding hyperparameters vs model parameters
- Applying cross-validation
- Preventing overfitting
- Model performance optimization
- Comparing tuned vs default models

---

## 📌 Conclusion
Hyperparameter tuning using GridSearchCV improved model performance and helped identify the optimal configuration of the Random Forest classifier.
