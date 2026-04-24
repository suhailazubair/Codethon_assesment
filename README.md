# Car Price Prediction in the US Market

##  Project Overview

A Chinese automobile company aims to enter the US market by manufacturing cars locally. To compete effectively, they need to understand the factors influencing car prices in the American market.

This project builds multiple machine learning models to analyze and predict car prices based on various features such as engine specifications, dimensions, and fuel efficiency.

---

##  Business Objective

* Identify key variables affecting car prices
* Understand how these variables influence pricing
* Build predictive models for pricing strategy
* Help the company design competitive and profitable cars

---

##  Dataset

The dataset contains various attributes of cars sold in the US market, including:

* Engine size
* Horsepower
* Fuel type
* Car dimensions
* Mileage (city & highway)
* Price (target variable)

---

##  Project Workflow

### 1. Data Preprocessing


* Handled missing values
* Converted categorical variables using one-hot encoding
* Performed feature scaling

---

### 2. Exploratory Data Analysis (EDA)

####  Key Insights:

* Price is **right-skewed** (most cars are affordable)
* Strong positive correlation with:

  * Engine size
  * Horsepower
  * Curb weight
* Strong negative correlation with:

  * City MPG
  * Highway MPG


---

### 3. Models Implemented

The following regression models were used:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor
* Support Vector Regressor (SVR)

---

### 4. Model Evaluation Metrics

Models were evaluated using:

* R² Score
* Mean Squared Error (MSE)
* Mean Absolute Error (MAE)

---

### 5. Best Model

* **Random Forest / Gradient Boosting** performed best
* These models handle:

  * Non-linear relationships
  * Outliers
  * Multicollinearity

---

### 6. Feature Importance

Top features affecting price:

* Engine size
* Horsepower
* Curb weight
* Car width

---

### 7. Hyperparameter Tuning

* Applied GridSearchCV on Random Forest
* Improved model performance after tuning

---

##  Key Business Insights

* Larger and more powerful cars are priced higher
* Fuel-efficient cars are generally cheaper
* Most demand lies in the **mid-range price segment**
* Luxury cars exist but are fewer in number

---

##  Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---


##  How to Run the Project

1. Clone the repository:


2. Open the notebook:



3. Run all cells

---

## ✅ Conclusion

This project successfully identifies key factors influencing car prices and builds predictive models to support business decisions. The insights can help the company optimize pricing, design, and market strategy for the US market.

---


