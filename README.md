<div align="center">

# 🚗 Electric Vehicle Data Analysis & Range Prediction

### End-to-End Data Analytics & Machine Learning Project using Python

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-4C72B0?style=for-the-badge)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter)

</div>

---

# 📑 Table of Contents

- Project Overview
- Objectives
- Dataset
- Technology Stack
- Project Workflow
- Data Cleaning
- Exploratory Data Analysis
- Machine Learning
- Model Performance
- Key Insights
- Repository Structure
- Future Improvements
- Author

---

# 📌 Project Overview

Electric Vehicles (EVs) are transforming the future of transportation through sustainable and eco-friendly mobility.

This project analyzes a **real-world Electric Vehicle dataset containing more than 289,000 records** to understand EV adoption trends, manufacturer performance, electric driving range, and geographical distribution.

The project also develops a **Machine Learning model** to predict the **Electric Range** of vehicles using **Linear Regression**.

---

# 🎯 Objectives

- Clean and preprocess raw EV data
- Handle missing values
- Perform Exploratory Data Analysis (EDA)
- Create insightful visualizations
- Analyze EV registration trends
- Build a Linear Regression model
- Predict Electric Vehicle Range
- Evaluate model performance

---

# 📂 Dataset

### Dataset Size

| Description | Value |
|------------|------:|
| Total Records | **289,564** |
| Features | **16** |
| Target Variable | **Electric Range** |

### Dataset Features

- Vehicle Manufacturer
- Vehicle Model
- Model Year
- Electric Vehicle Type
- County
- City
- Electric Range
- CAFV Eligibility
- Latitude
- Longitude
- and more...

---

# 🛠 Technology Stack

| Category | Tools |
|----------|-------|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-Learn |
| Development | Jupyter Notebook |

---

# 🔄 Project Workflow

```text
Raw Dataset
     │
     ▼
Data Cleaning
     │
     ▼
Missing Value Handling
     │
     ▼
Feature Engineering
     │
     ▼
Exploratory Data Analysis
     │
     ▼
Data Visualization
     │
     ▼
Machine Learning
     │
     ▼
Prediction
     │
     ▼
Model Evaluation
```

---

# 🧹 Data Cleaning

The following preprocessing techniques were performed:

✔ Missing Value Handling

✔ Duplicate Value Checking

✔ Data Type Validation

✔ VIN Anonymization

✔ Latitude & Longitude Extraction

✔ Feature Engineering

✔ One-Hot Encoding

---

# 📊 Exploratory Data Analysis

The following visualizations were created:

- Top 5 Electric Vehicle Manufacturers
- Top 5 Electric Vehicle Models
- Top 10 Counties by EV Registrations
- EV Adoption by Model Year
- Average Electric Range
- CAFV Eligibility Distribution
- Top Manufacturers by Average Electric Range
- Electric Range vs Model Year
- County Registration Heatmap
- Actual vs Predicted Electric Range

---

# 🤖 Machine Learning

### Model

**Linear Regression**

### Input Features

- Model Year
- Make
- Model
- Electric Vehicle Type
- CAFV Eligibility

### Target Variable

Electric Range

### Data Split

| Dataset | Records |
|---------|---------:|
| Training | **231,056** |
| Testing | **57,765** |

---

# 📈 Model Performance

| Metric | Value |
|---------|-------:|
| R² Score | **0.9577** |
| Mean Absolute Error | **7.34 Miles** |
| Root Mean Squared Error | **15.68 Miles** |

### Performance Summary

The Linear Regression model explains approximately **95.77%** of the variation in Electric Vehicle driving range, demonstrating excellent predictive capability.

---

# 🔍 Key Insights

- Tesla is the leading EV manufacturer.
- Model Y is the most popular EV model.
- King County has the highest EV registrations.
- EV adoption has increased rapidly after 2020.
- Most vehicles have unknown CAFV eligibility due to insufficient battery research.
- Electric range differs significantly across manufacturers and model years.

---

# 📁 Repository Structure

```text
Electric-Vehicle-Analysis/
│
├── Electric Vehicle Analysis.ipynb
├── README.md
├── electric_vehicle_data.csv
├── requirements.txt
│
├── images/
│     ├── top_manufacturers.png
│     ├── model_year_trend.png
│     ├── county_heatmap.png
│     ├── cafv_distribution.png
│     └── actual_vs_predicted.png
│
└── LICENSE
```

---

# 📷 Project Preview

> Add screenshots here after uploading them to the **images** folder.

Example:

```markdown
![Top Manufacturers](images/top_manufacturers.png)

![Model Year Trend](images/model_year_trend.png)

![Actual vs Predicted](images/actual_vs_predicted.png)
```

---

# 🚀 Future Improvements

- Random Forest Regression
- XGBoost Regression
- Hyperparameter Tuning
- Streamlit Web Application
- Flask API Deployment
- Interactive Power BI Dashboard

---

# 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Machine Learning
- Regression Modeling
- Data Visualization
- Model Evaluation
- Python Data Science Workflow

---

# 👩‍💻 Author

## **Guna Sundhari**

**Artificial Intelligence & Data Science Student**

🔗 LinkedIn:
> Add your LinkedIn profile link

💻 GitHub:
> Add your GitHub profile link

---

<div align="center">

### ⭐ If you found this project useful, please consider giving it a Star!

**Thank you for visiting this repository!**

</div>
