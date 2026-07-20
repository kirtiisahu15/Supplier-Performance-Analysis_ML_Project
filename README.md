# Supplier Chain Performance Analysis

## Project Overview
This project focuses on analyzing supplier performance data and building a machine learning pipeline to predict supplier performance indicators. The project includes data preprocessing, cleaning, visualization, feature engineering, and model preparation.

The aim of this project is to identify supplier patterns and improve supplier performance evaluation through data analysis techniques.

---

## Dataset Information

The dataset contains supplier-related information such as:

- PerformInd
- FinancialHealthScore
- SupplierAssociationYears
- SupplierIncome
- SupplierCategory
- SupplierLocationCode
- SupplierDistance
- FeedbackLastYear
- FeedbackThisYear
- SelfAppraisalQ1 – SelfAppraisalQ6
- SupplierVisits
- Last Visit information

Target Variable:

**PerformInd**

Where:

- 0 → Low Performance
- 1 → High Performance

---

## Libraries Used

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import plotly.express as exp
import seaborn as sns
```

---

## Data Loading

Dataset loaded using pandas:

```python
data = pd.read_excel("SupplierPerformance.xlsx")
```

---

# Data Analysis

Basic dataset analysis performed:

- Checked dataset columns
- Explored target variable distribution
- Used value_counts()
- Identified categorical and numerical variables

Example:

```python
data.columns

data["PerformInd"].value_counts()

data["SupplierCategory"].value_counts()
```

---

# Data Cleaning

Performed preprocessing steps:

### Missing Value Handling

Filled missing values using:

```python
fillna()
```

Example:

```python
data["FinancialHealthScore"].fillna(
data["FinancialHealthScore"].median()
)
```

### Removed unnecessary columns

```python
data.drop(["id","SupplierLocationCode"],axis=1)
```

---

# Target Variable Separation

Features and target variable separated:

```python
x=data.drop("PerformInd",axis=1)

y=data["PerformInd"]
```

---

# Data Visualization

Correlation analysis performed using Heatmap.

```python
sns.heatmap(
data.select_dtypes(["int","float"]).corr()
)
```

Purpose:

- Find relationship among variables
- Identify important features
- Detect highly correlated columns

---

# Train Test Splitting

Dataset split into training and testing datasets.

```python
from sklearn.model_selection import train_test_split

x_train,x_test,y_train,y_test=
train_test_split(
x,y,
test_size=0.2,
random_state=42
)
```

---

# Separate Numerical and Categorical Features

Numerical columns:

```python
x_train.select_dtypes(
["int","float"]
)
```

Categorical columns:

```python
x_train.select_dtypes(
["object"]
)
```

---

# Numerical Pipeline

Used StandardScaler for numerical feature scaling.

```python
from sklearn.pipeline import Pipeline

num_pipeline=Pipeline([
("scaler",StandardScaler())
])
```

---

# Categorical Pipeline

Used OneHotEncoder for categorical columns.

```python
cat_pipeline=Pipeline([
("encoder",
OneHotEncoder(
handle_unknown="ignore"
))
])
```

---

# Project Workflow

1. Import Libraries

2. Load Dataset

3. Data Analysis

4. Data Cleaning

5. Missing Value Handling

6. Remove Unnecessary Columns

7. Data Visualization

8. Feature Selection

9. Train Test Split

10. Create Pipelines

11. Model Preparation

---

## Screenshots

### Dataset
![Dataset](Screenshots/dataset.jpeg)

### Data Cleaning
![Data Cleaning](Screenshots/data_cleaning.jpeg)

### Converting Columns
![Converting Columns](Screenshots/converting_columns.jpeg)

### Column Transformer
![Column Transformer](Screenshots/column_transformer.jpeg)

### Data Splitting
![Data Splitting](Screenshots/data_splitting.jpeg)

### Overfitting Check
![Overfitting Check](Screenshots/overfitting_check.jpeg)

### Evaluation Matrix
![Evaluation Matrix](Screenshots/evaluation_matrix.jpeg)

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-Learn
- Jupyter Notebook
- VS Code

---

## Author

Kirti Sahu