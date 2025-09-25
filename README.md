# 🏡 Linear Regression on Housing Dataset  

## 📌 Objective  
This project demonstrates the implementation of **Simple and Multiple Linear Regression** using the Housing dataset. The goal is to predict **house prices** based on features like area, number of bedrooms, bathrooms, and other property characteristics.  

---

## ⚙️ Tools & Libraries  
- **Python**  
- **Pandas** (data handling)  
- **NumPy** (numerical operations)  
- **Matplotlib & Seaborn** (visualizations)  
- **Scikit-learn** (Linear Regression, metrics, preprocessing, model evaluation)  

---

## 📂 Dataset  
The dataset used is **Housing.csv**, containing 545 rows and 13 columns:  
- **Target Variable**: `price` (House Price)  
- **Features**:  
  - Numerical: `area`, `bedrooms`, `bathrooms`, `stories`, `parking`  
  - Categorical: `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `prefarea`, `furnishingstatus`  

---

## 🔑 Steps Performed  

### 1. Data Loading & Preprocessing  
- Loaded dataset (`Housing.csv`) using Pandas  
- Converted categorical features into numerical format using **one-hot encoding**  

### 2. Simple Linear Regression (`price ~ area`)  
- Trained a regression model using **area** as the only predictor  
- Evaluated model using **MAE, MSE, R²**  
- Plotted **regression line** vs. actual prices  
- Interpreted slope (coefficient) & intercept  

### 3. Multiple Linear Regression (`price ~ all features`)  
- Trained a regression model using **all available features**  
- Evaluated model using **MAE, MSE, R²**  
- Extracted and visualized **coefficients** to understand feature importance  

---

## 📊 Results  

- **Simple Linear Regression**  
  - Positive correlation between **area** and **price**  
  - Regression line showed reasonable fit  
  - Example metrics:  
    - MAE: ~1,000,000  
    - MSE: ~1.75e12  
    - R²: ~0.65  

- **Multiple Linear Regression**  
  - Improved accuracy compared to simple regression  
  - Identified most influential features affecting price  
  - Example metrics:  
    - MAE: ~970,000  
    - MSE: ~1.75e12  
    - R²: ~0.65  

---

## 📈 Evaluation Metrics Used  
- **MAE (Mean Absolute Error)** – average absolute difference between predicted and actual values  
- **MSE (Mean Squared Error)** – penalizes large errors  
- **R² Score** – measures variance explained by the model  


