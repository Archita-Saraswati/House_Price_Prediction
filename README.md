# 🏠 House Price Prediction using Machine Learning

This project aims to predict house prices based on various features using machine learning algorithms. It follows a typical regression pipeline including data preprocessing, model training, and evaluation.

---

## 🎯 Objective

To build a predictive model that estimates house prices using features such as location, area, number of rooms, and other relevant parameters.

---

## 🛠️ Technologies Used

### 📌 Programming Language:
- **Python 3.x**

### 📚 Libraries and Tools:
- **Pandas** – For data loading and manipulation
- **NumPy** – For numerical computation
- **Matplotlib & Seaborn** – For data visualization
- **Scikit-learn** – For machine learning models and evaluation
  - Linear Regression
  - Train-Test Split
  - Mean Absolute Error, R² Score

### 💻 Environment:
- Jupyter Notebook / Google Colab

---

## 📂 Dataset

- Source: Custom CSV file included in the project
- Contains features such as:
  - Location
  - Area (sqft)
  - Bedrooms
  - Bathrooms
  - Price (target variable)

---

## 🔄 Workflow

1. **Data Loading & Exploration**
   - Load CSV data using Pandas
   - Visualize feature distributions and correlations

2. **Data Cleaning & Preprocessing**
   - Handle missing values
   - Encode categorical variables (like location)
   - Normalize numerical data if required

3. **Model Building**
   - Apply **Linear Regression** model
   - Split data using `train_test_split`

4. **Model Evaluation**
   - Evaluate using:
     - R² Score
     - Mean Absolute Error (MAE)
     - Mean Squared Error (MSE)

---

## 📈 Output

- The trained model predicts prices for given inputs
- Can be extended into a web interface for real-world use

---

## 🚀 Future Scope

- Use advanced models like:
  - Random Forest Regressor
  - XGBoost
  - Lasso/Ridge Regression
- Create a web application using Flask or Streamlit
- Incorporate more real-world data from APIs or portals like Kaggle/Zillow

---


