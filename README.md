# Heart Disease Prediction Using Machine Learning

A machine learning project that predicts the likelihood of heart disease using patient health and clinical data.

## 📌 Project Overview

This project uses Python and machine learning classification algorithms to predict whether a patient has heart disease based on clinical features.

The project includes data analysis, exploratory data analysis (EDA), preprocessing, model training, evaluation, and feature importance analysis.

## 🛠️ Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Machine Learning

## 📊 Dataset

The project uses the **Heart Disease Cleveland Dataset** containing:

* 303 patient records
* 13 input features
* 1 target variable

The target variable represents:

* `0` → No Heart Disease
* `1` → Heart Disease

## 🔍 Exploratory Data Analysis

The following analyses were performed:

* Statistical summary
* Target distribution
* Age distribution
* Heart disease by gender
* Correlation heatmap
* Feature distribution analysis

## 🤖 Machine Learning Models

Three classification models were trained:

1. Logistic Regression
2. Decision Tree
3. Random Forest

## 📈 Model Performance

| Model               |   Accuracy |
| ------------------- | ---------: |
| Logistic Regression |     86.89% |
| Decision Tree       |     73.77% |
| **Random Forest**   | **88.52%** |

Random Forest achieved the highest accuracy and was selected as the best-performing model.

### Random Forest Performance

* Accuracy: **88.52%**
* Precision: **0.89**
* Recall: **0.89**
* F1-Score: **0.89**

## ⭐ Feature Importance

The most important features identified by the Random Forest model were:

* Maximum heart rate (`thalach`)
* Chest pain type (`cp`)
* Thalassemia (`thal`)
* Number of major vessels (`ca`)
* Age (`age`)

## 🔮 Sample Prediction

A sample test patient was evaluated using the Random Forest model.

**Prediction:** No Heart Disease
**Estimated probability of heart disease:** 24%

## 📁 Project Structure

```text
Heart-Disease-Prediction/
│
├── Heart_Disease_Prediction.ipynb
├── Heart_disease_cleveland_new.csv
└── README.md
```

## 🎯 Conclusion

Among the three models tested, Random Forest achieved the best overall performance with an accuracy of **88.52%**. The project demonstrates how machine learning can be applied to analyze clinical data and build a binary classification model for heart disease prediction.


