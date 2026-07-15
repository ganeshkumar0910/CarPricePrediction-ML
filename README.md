# 🚗 Used Car Price Prediction using Machine Learning

Predict the market price of used cars using Machine Learning with a complete end-to-end data science workflow.

This project demonstrates how raw automobile listing data can be cleaned, transformed, analyzed, and used to build a predictive regression model capable of estimating used car prices.

---

## 📌 Project Overview

Buying or selling a used car often involves uncertainty regarding its fair market value.

This project builds a Machine Learning model that predicts the expected selling price of a used car based on several important vehicle attributes such as:

- Car Name
- Company
- Manufacturing Year
- Kilometers Driven
- Fuel Type

The project covers the complete ML pipeline from raw data preprocessing to model deployment preparation.

---

## 🚀 Features

- Data Cleaning
- Missing Value Handling
- Exploratory Data Analysis (EDA)
- Feature Engineering
- One-Hot Encoding
- Machine Learning Pipeline
- Linear Regression Model
- Model Evaluation
- Model Serialization using Pickle
- Price Prediction for Custom Inputs

---

## 📂 Project Structure

```
.
├── carprice.ipynb
├── quikr_car - quikr_car.csv
├── LinearRegressionModel.pkl
├── Cleaned_Car_data.csv
└── README.md
```

---

## 📊 Dataset

The dataset contains used car listings collected from Quikr.

Features include:

- Name
- Company
- Year
- Price
- Kilometers Driven
- Fuel Type

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pickle

---

## ⚙️ Machine Learning Workflow

### 1. Data Preprocessing

- Removed invalid records
- Converted data types
- Removed missing values
- Cleaned price values
- Cleaned kilometer values
- Standardized car names

---

### 2. Exploratory Data Analysis

Visualizations were created to understand relationships between:

- Company vs Price
- Fuel Type vs Price
- Kilometers Driven vs Price
- Manufacturing Year vs Price

---

### 3. Feature Engineering

Selected important features:

- Car Name
- Company
- Year
- Kilometers Driven
- Fuel Type

Categorical variables were encoded using:

- OneHotEncoder

---

### 4. Model Building

A Scikit-learn Pipeline was created using:

- ColumnTransformer
- OneHotEncoder
- Linear Regression

This ensures preprocessing and prediction are handled together.

---

### 5. Model Evaluation

The model was evaluated using:

- Train-Test Split
- R² Score

Multiple random states were tested to obtain the best-performing model.

---

### 6. Model Saving

The trained model is exported as:

```
LinearRegressionModel.pkl
```

This allows future predictions without retraining.

---

## 📈 Example Prediction

Input:

| Feature | Value |
|---------|------|
| Name | Maruti Suzuki Swift |
| Company | Maruti |
| Year | 2019 |
| Kilometers Driven | 100 |
| Fuel Type | Petrol |

Output:

```
Predicted Price = ₹XXXXX
```

---

## 💡 Skills Demonstrated

- Data Cleaning
- Data Analysis
- Feature Engineering
- Data Visualization
- Machine Learning
- Regression
- Scikit-learn Pipelines
- Model Serialization
- Predictive Analytics

---

## 🎯 Future Improvements

- Compare multiple regression algorithms
- Hyperparameter tuning
- Streamlit Web App
- Flask API Deployment
- Cross Validation
- Feature Importance Analysis

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

Feel free to fork the repository and submit a pull request.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Ganesh kumar Reddy Thugu**

Artificial Intelligence Engineer | Machine Learning Enthusiast

If you found this project useful, consider giving it a ⭐ on GitHub.