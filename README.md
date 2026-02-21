# 🚗 CarDekho Used Cars Data Analysis & Price Prediction

## 📌 Project Overview

This project performs comprehensive **Exploratory Data Analysis (EDA), Statistical Hypothesis Testing, and Machine Learning modeling** on the CarDekho Used Cars dataset to identify the key factors affecting car selling prices and predict prices using Linear Regression.

The analysis includes:

* Data Cleaning & Feature Engineering
* Exploratory Data Analysis & Visualization
* Correlation Analysis
* Statistical Hypothesis Testing (T-Test)
* Machine Learning Model (Linear Regression)
* Model Performance Evaluation

---

## 🎯 Objectives

The main objectives of this project are:

* Identify the most important features affecting car selling price
* Perform statistical validation using hypothesis testing
* Discover patterns and relationships in used car data
* Build a machine learning model to predict car prices

---

## 📊 Dataset Information

**Dataset Name:** CarDekho Used Cars Dataset

The dataset contains information such as:

* Selling Price (Target Variable)
* Year
* Fuel Type
* Transmission Type
* Engine
* Mileage
* Max Power
* Owner Type
* Car Specifications

---

## 🧹 Data Cleaning & Preparation

The following preprocessing steps were performed:

* Removed irrelevant and redundant columns
* Handled categorical variables using encoding
* Prepared final dataset for analysis and modeling

---

## 📈 Exploratory Data Analysis (EDA)

EDA was performed to understand:

* Distribution of selling price
* Feature relationships with price
* Data trends and patterns

### Key Visualizations:

* Selling Price Distribution Histogram
* Correlation Heatmap
* Scatter plots of important predictors

---

## 📊 Correlation Analysis

Correlation heatmap was used to identify features strongly related to selling price.

### Key Finding:

* **Max Power**
* **Engine**
* **Year**

were among the strongest predictors of car price.

---

## 📉 Statistical Hypothesis Testing (T-Test)

### Objective:

To test whether **Transmission Type affects Selling Price**

### Hypothesis:

* H₀: No significant difference in price
* H₁: Significant difference in price

### Result:

* P-value < 0.05
* Null hypothesis rejected

### Conclusion:

Transmission type significantly affects car selling price.

---

## 🤖 Machine Learning Model

### Model Used:

Linear Regression

### Steps Performed:

* Train-Test Split (80-20)
* Feature Scaling
* Model Training
* Model Prediction

---

## 📊 Model Performance Metrics

Model evaluated using:

* R² Score
* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)

The model successfully identified key price influencing factors.

---

## 🛠️ Technology Stack

### Programming Language

* Python

### Libraries Used

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* SciPy

### Tools

* Jupyter Notebook
* Git
* GitHub
* VS Code

### Database

* CSV Dataset (CarDekho)

---

## 📂 Project Structure

```
CarDekho-Data-Analysis
│
├── Anjani_Kumar_240382_DAP_Mini_Project.ipynb
├── cardekho_imputated.xlsx
└── README.md
```

---

## 🔍 Key Insights

* Newer cars have higher selling prices
* Automatic cars tend to have higher price
* Engine power strongly affects price
* Statistical testing confirmed feature impact
* Linear Regression model successfully predicted prices

---

## 🚀 Future Improvements

* Apply advanced ML models (Random Forest, XGBoost)
* Improve prediction accuracy
* Build web application
* Deploy model

---

## 👨‍💻 Author

**Anjani Kumar**
```
Course: Data Analytics using Python
Institution: BML Munjal University
```
---

## ⭐ If you like this project, please give it a star!
