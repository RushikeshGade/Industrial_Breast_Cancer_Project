# 🩺 Breast Cancer Detection Using Machine Learning

## 📖 Project Overview

This project implements a **Breast Cancer Detection System** using **Machine Learning** with the **Random Forest Classifier**. The model is trained on the **Wisconsin Breast Cancer Dataset** to classify tumors as either **Benign (Non-Cancerous)** or **Malignant (Cancerous)**.

The project demonstrates a complete end-to-end machine learning workflow including data preprocessing, missing value handling, model training, evaluation, feature importance analysis, and model serialization using Scikit-learn Pipelines.

---

# 🎯 Objectives

* Detect breast cancer using machine learning.
* Handle missing values effectively.
* Build a robust classification pipeline.
* Evaluate model performance using standard metrics.
* Save and reuse the trained model.

---

# 🚀 Features

* Automatic dataset loading
* Missing value handling with `SimpleImputer`
* Data preprocessing using Scikit-learn Pipeline
* Random Forest Classifier
* Train/Test dataset splitting
* Model evaluation
* Confusion Matrix generation
* Classification Report
* Feature Importance visualization
* Model saving with Joblib
* Model loading for future predictions

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Joblib

---

# 📂 Dataset

Dataset Used:

**Wisconsin Breast Cancer Dataset**

Features include:

* Clump Thickness
* Uniformity of Cell Size
* Uniformity of Cell Shape
* Marginal Adhesion
* Single Epithelial Cell Size
* Bare Nuclei
* Bland Chromatin
* Normal Nucleoli
* Mitoses

Target Classes:

* **2 → Benign**
* **4 → Malignant**

---

# 🔄 Machine Learning Workflow

```text
Raw Dataset
      │
      ▼
Load Data
      │
      ▼
Add Headers
      │
      ▼
Handle Missing Values
      │
      ▼
Train/Test Split
      │
      ▼
Pipeline
 ├── SimpleImputer
 └── Random Forest
      │
      ▼
Model Training
      │
      ▼
Prediction
      │
      ▼
Performance Evaluation
      │
      ▼
Save Trained Model
```

---






### Install Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn joblib
```


# 📊 Model Evaluation Metrics

The trained model is evaluated using:

* Training Accuracy
* Testing Accuracy
* Confusion Matrix
* Precision
* Recall
* F1-Score
* Classification Report

---

# 📈 Visualization

The project generates:

* Feature Importance Graph
* Confusion Matrix Visualization

These plots help explain which medical features contribute most to the classification process.

---


# 🔮 Future Enhancements

* Support additional classification algorithms (SVM, XGBoost, Logistic Regression)
* Hyperparameter tuning using GridSearchCV
* Cross-validation for robust evaluation
* Web application using Streamlit or Flask
* REST API deployment
* Integration with hospital information systems
* Explainable AI using SHAP or LIME

---

# 👨‍💻 Author

**Rushikesh Gade**

Artificial Intelligence | Machine Learning | Data Science Enthusiast

---


