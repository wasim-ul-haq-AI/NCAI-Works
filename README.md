
# 🌱 Crop Disease Classification Using Machine Learning

## 📌 Project Overview

Crop diseases can significantly reduce agricultural productivity and crop quality. Early and accurate disease detection is essential for improving crop management and minimizing losses.

This project presents a Machine Learning-based approach for classifying crop diseases from leaf images. Multiple machine learning algorithms were trained and evaluated to identify the most effective model for disease classification.

---

## 🎯 Objectives

* Develop an automated crop disease classification system.
* Perform image preprocessing and feature extraction.
* Train and compare multiple Machine Learning models.
* Evaluate model performance using standard classification metrics.
* Identify the best-performing model for disease prediction.

---

## 📂 Dataset

The project uses a publicly available crop disease image dataset containing images of healthy and diseased plant leaves.

### Dataset Structure

```text
dataset/
│
├── train/
│   ├── Class_1
│   ├── Class_2
│   └── ...
│
└── val/
    ├── Class_1
    ├── Class_2
    └── ...
```

---

## 🔍 Exploratory Data Analysis (EDA)

The following analyses were performed:

* Dataset structure inspection
* Class distribution analysis
* Sample image visualization
* Image dimension analysis
* Corrupted image detection

---

## 🖼️ Image Preprocessing

The preprocessing pipeline includes:

* Image loading
* Image resizing
* Color conversion
* Image normalization
* Data quality verification

---

## 🔬 Feature Extraction

Traditional Machine Learning models cannot directly process images. Therefore, image features were extracted before training.

Feature extraction techniques include:

* Histogram of Oriented Gradients (HOG)
* Color-based features
* Texture-based features

These extracted features were converted into numerical feature vectors for model training.

---

## 🤖 Machine Learning Models

The following Machine Learning algorithms were trained and evaluated:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. K-Nearest Neighbors (KNN)
5. Support Vector Machine (SVM)
6. XGBoost

---

## ⚙️ Hyperparameter Tuning

Model performance was improved through hyperparameter optimization using systematic tuning techniques.

Examples include:

* Number of estimators
* Maximum tree depth
* Learning rate
* Kernel selection
* Regularization parameters

---

## 📊 Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

---

## 📈 Model 

A comparative analysis was performed to evaluate the strengths and weaknesses of each model.

| Model               
| ------------------- 
| Logistic Regression 
| Decision Tree       
| Random Forest     
| KNN                 
| SVM                 
| XGBoost             

---

## 🏆 Best Model

The best-performing model was selected based on evaluation metrics and overall classification performance.

The trained model was saved for future predictions and deployment.

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* OpenCV
* Matplotlib
* Scikit-learn
* XGBoost
* Kaggle Notebook

---

## 🚀 Project Workflow

```text
Dataset Collection
        ↓
Data Exploration
        ↓
Image Preprocessing
        ↓
Feature Extraction
        ↓
Feature Scaling
        ↓
Model Training
        ↓
Hyperparameter Tuning
        ↓
Model Evaluation
        ↓
Model Comparison
        ↓
Best Model Selection
        ↓
Prediction
```

---

## 📌 Future Improvements

* Implement Deep Learning-based CNN models.
* Apply Transfer Learning using pre-trained architectures.
* Develop a web application for real-time disease prediction.
* Expand support for additional crop species and diseases.

---

## 👨‍💻 Author

**Wasim Ulhaq**

Passionate about Artificial Intelligence, Machine Learning, Computer Vision, and Data Science.

---

## ⭐ Support

If you found this project useful, consider giving it a star and sharing your feedback.
