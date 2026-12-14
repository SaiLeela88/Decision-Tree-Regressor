# 🏡 House Price Prediction Using Decision Tree Regressor

## 1. Project Overview

House Price Prediction Using Decision Tree Regressor is a Supervised Machine Learning project developed using Python and Scikit-learn.

The main objective of this project is to predict house prices based on the area of a house measured in square feet. A Decision Tree Regressor algorithm is implemented to identify patterns and relationships between house area and selling price.

The project follows a structured Machine Learning workflow, including data collection, data exploration, Exploratory Data Analysis (EDA), feature selection, train-test splitting, model building, prediction, evaluation, and visualization.

The model is trained using historical housing data and evaluated on unseen test data to understand its predictive performance.

**Project Type:** Supervised Machine Learning – Regression

**Algorithm:** Decision Tree Regressor

**Programming Language:** Python

**Development Environment:** Jupyter Notebook

---

## 2. Project Objectives

The major objectives of this project are:

- To understand the structure and characteristics of the housing dataset.
- To perform data exploration and statistical analysis.
- To identify the relationship between house area and house price.
- To calculate the correlation between the input feature and target variable.
- To identify unusual values and outliers using statistical techniques.
- To select relevant independent and dependent variables.
- To divide the dataset into training and testing sets.
- To implement a Decision Tree Regressor model using Scikit-learn.
- To predict house prices using the trained model.
- To evaluate model performance using regression evaluation metrics.
- To visualize actual and predicted house prices.
- To understand how the maximum depth parameter controls decision tree complexity.

---

## 3. Dataset Description

The project uses the `housing_price_dataset.csv` dataset, which contains housing information such as area, number of bedrooms, bathrooms, neighborhood, construction year, and house price.

### Dataset Information

| Attribute | Details |
|---|---|
| Dataset Name | housing_price_dataset.csv |
| Total Records | 50,000 |
| Total Columns | 6 |
| Target Variable | Price |
| Selected Input Feature | SquareFeet |
| Problem Type | Regression |
| Missing Values | 0 |

### Dataset Features

| Column Name | Description | Data Type |
|---|---|---|
| SquareFeet | Total area of the house in square feet | Integer |
| Bedrooms | Number of bedrooms in the house | Integer |
| Bathrooms | Number of bathrooms in the house | Integer |
| Neighborhood | Location category of the house | String |
| YearBuilt | Year in which the house was constructed | Integer |
| Price | Selling price of the house | Float |

**Important:** Although the dataset contains six columns, this implementation selects only `SquareFeet` as the independent variable and `Price` as the dependent variable.

---

## 4. Technologies and Libraries Used

The project was developed using the following technologies and Python libraries.

| Technology / Library | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Writing and executing Python code |
| Pandas | Data loading, manipulation, and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Scikit-learn | Machine Learning model development and evaluation |

### Scikit-learn Modules Used

- `train_test_split` – Dividing the dataset into training and testing sets.
- `DecisionTreeRegressor` – Building the Decision Tree regression model.
- `plot_tree` – Visualizing the trained decision tree.
- `mean_squared_error` – Calculating Mean Squared Error.
- `r2_score` – Calculating the coefficient of determination.

---

## 5. Machine Learning Workflow

### Step 1: Import Required Libraries

The first step is importing the necessary Python libraries for data manipulation, visualization, model development, and evaluation.

Libraries imported:

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

These libraries provide the required functions to perform data analysis and implement the Machine Learning algorithm.

### Step 2: Data Collection

The housing dataset is loaded into a Pandas DataFrame using the `read_csv()` function.

```python
import pandas as pd

df = pd.read_csv("housing_price_dataset.csv")
```

The following operations are performed:

- Load the CSV dataset.
- Display the first five records using `head()`.
- Check the dataset dimensions using `shape`.
- Examine column information using
