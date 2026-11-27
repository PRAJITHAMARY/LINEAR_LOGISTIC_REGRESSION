
<div align="center">

# Garment Worker Productivity Prediction
### Predicting Production Performance Using Machine Learning

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:142B5E,50:167D83,100:2EC4A6&height=220&section=header&text=Productivity%20Prediction&fontSize=40&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Exploring%20Regression%20and%20Classification&descAlignY=58&descSize=16)

![Typing SVG](https://readme-typing-svg.demolab.com?font=Poppins&weight=500&size=19&pause=1000&color=2EC4A6&center=true&vCenter=true&width=700&lines=Predicting+Garment+Worker+Productivity;Turning+Production+Data+Into+Insights;Exploring+Regression+and+Classification;Building+Machine+Learning+Models)

![Python](https://img.shields.io/badge/Python-Data%20Science-142B5E?style=for-the-badge&logo=python&logoColor=2EC4A6)
![Project](https://img.shields.io/badge/Project-Machine%20Learning-167D83?style=for-the-badge)
![Models](https://img.shields.io/badge/Models-Regression%20%26%20Classification-2EC4A6?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-142B5E?style=for-the-badge)

</div>

---


## 📌 Project Overview

**Garment Worker Productivity Prediction** is a Machine Learning project focused on analysing and predicting employee productivity in the garment manufacturing industry.

The project uses the **Productivity Prediction of Garment Employees** dataset to understand production-related patterns and develop predictive models.

Two machine learning tasks are performed:

- **Regression:** Predicting continuous actual productivity values.
- **Classification:** Predicting whether workers achieve their targeted productivity.

This project demonstrates data preprocessing, exploratory data analysis, feature engineering, model development, evaluation, hyperparameter tuning, and model interpretation.

### 🎯 Project Objectives

- Analyse garment worker productivity data.
- Understand production-related features and patterns.
- Identify and handle missing values.
- Perform data cleaning and preprocessing.
- Build Linear Regression and Ridge Regression models.
- Develop a Logistic Regression classification model.
- Evaluate models using appropriate performance metrics.
- Apply cross-validation and hyperparameter tuning.
- Interpret important model coefficients.
- Follow data leakage prevention practices.

---

## 📊 Project Highlights

| Project Information | Details |
|---|---|
| Dataset | Garment Worker Productivity |
| Total Records | 1,197 |
| Total Features | 15 |
| Regression Models | Linear Regression, Ridge Regression |
| Classification Model | Logistic Regression |
| Training Data | 80% |
| Testing Data | 20% |
| Cross-Validation | 5-Fold |
| Hyperparameter Tuning | GridSearchCV |

### 📈 Model Performance Highlights

| Metric | Result |
|---|---:|
| Best Regression Test R² | 0.1812 |
| Regression Model | Ridge Regression |
| Classification Accuracy | 68.33% |
| Classification F1-score | 0.7610 |
| Best Ridge Alpha | 10 |
| Best Logistic C | 10 |

---

## 🔍 Exploratory Data Analysis

The project explores the dataset through multiple analytical dimensions.

### 1. Data Understanding

- Dataset loading and inspection.
- Understanding rows and columns.
- Data types and structural overview.
- Statistical summaries.
- Duplicate-record checking.

### 2. Data Cleaning

- Missing-value identification.
- Duplicate-record verification.
- Data-type verification.
- Department label standardisation.
- Date-column preparation.
- Data consistency checks.

### 3. Univariate Analysis

- Actual productivity distribution.
- Numerical feature distributions.
- Productivity-related variable summaries.

### 4. Bivariate Analysis

- Department-wise productivity comparison.
- Relationships between productivity-related features.
- Analysis of numerical and categorical variables.

### 5. Missing Value Analysis

- Identification of missing WIP values.
- Department-wise missing-value investigation.
- Observation that all 506 missing WIP values belong to the finishing department.

---

## ⚙️ Data Preprocessing

The dataset was prepared for machine learning using preprocessing pipelines.

### 1. Feature Engineering

- Converted the date column into datetime format.
- Extracted month from the date.
- Extracted day of the month.
- Converted team identifiers into categorical values.

### 2. Missing Value Handling

| Feature Type | Technique |
|---|---|
| Numerical Features | Median Imputation |
| Categorical Features | Most Frequent Imputation |
| WIP Missingness | Missing Value Indicator |

### 3. Feature Scaling and Encoding

- StandardScaler for numerical features.
- OneHotEncoder for categorical features.
- Unknown categories handled using `handle_unknown='ignore'`.

### 4. Train-Test Split

| Dataset | Percentage |
|---|---:|
| Training Set | 80% |
| Testing Set | 20% |

Stratified splitting was used for classification to preserve class proportions.

### 5. Data Leakage Prevention

- Target variables were excluded from input features.
- Preprocessing was integrated into machine learning pipelines.
- Preprocessing parameters were fitted using training data.
- Cross-validation was performed within the pipeline.

---

## 🤖 Machine Learning Models

The project implements three machine learning algorithms.

### 1. Linear Regression

Linear Regression was implemented as the baseline regression model to predict actual productivity.

**Evaluation Metrics:**

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### 2. Ridge Regression

Ridge Regression was implemented using L2 regularization to control coefficient magnitudes.

**Hyperparameter Tuning:**

| Configuration | Value |
|---|---|
| Parameter | Alpha |
| Candidate Values | 0.01, 0.1, 1, 10, 100 |
| Tuning Method | GridSearchCV |
| Cross-Validation | 5-Fold |
| Scoring Metric | R² |
| Best Alpha | 10 |

### 3. Logistic Regression

Logistic Regression was implemented to predict whether workers meet their targeted productivity.

**Classification Target:**

- `1` - Target Met
- `0` - Target Not Met

**Evaluation Metrics:**

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Class imbalance was addressed using `class_weight='balanced'`.

**Hyperparameter Tuning:**

| Configuration | Value |
|---|---|
| Parameter | C |
| Candidate Values | 0.01, 0.1, 1, 10, 100 |
| Tuning Method | GridSearchCV |
| Cross-Validation | 5-Fold |
| Scoring Metric | F1-score |
| Best C | 10 |

---

## 📊 Model Evaluation

### 1. Regression Results

| Metric | Linear Regression | Ridge Regression |
|---|---:|---:|
| MAE | 0.1106 | 0.1083 |
| RMSE | 0.1495 | 0.1474 |
| R² | 0.1584 | 0.1812 |

**Observation:** Ridge Regression performed slightly better than Linear Regression on the test dataset.

### 2. Classification Results

| Metric | Logistic Regression | Tuned Logistic Regression |
|---|---:|---:|
| Accuracy | 0.6833 | 0.6792 |
| Precision | 0.8462 | 0.8451 |
| Recall | 0.6914 | 0.6857 |
| F1-score | 0.7610 | 0.7571 |

**Observation:** Hyperparameter tuning did not improve the test F1-score compared with the initial Logistic Regression model.

### 3. Class Distribution

| Class | Observations | Percentage |
|---|---:|---:|
| Target Met | 875 | 73.10% |
| Target Not Met | 322 | 26.90% |

The classification dataset showed an imbalance between the two target classes.

---

## 📉 Model Interpretation

### 1. Ridge Regression Coefficients

The Ridge Regression coefficients were examined to understand the relationship between input features and predicted productivity.

Important features included:

- Number of workers (`no_of_workers`)
- Standard Minute Value (`smv`)
- Targeted productivity (`targeted_productivity`)
- Team-related categorical features

### 2. Logistic Regression Coefficients

Logistic Regression coefficients were analysed to understand their association with the predicted log-odds of meeting the productivity target.

- Positive coefficients increase predicted log-odds.
- Negative coefficients decrease predicted log-odds.
- Categorical coefficients are interpreted relative to their reference categories.

These coefficients describe model associations and do not establish causal relationships.

---

## 💡 Key Findings

Based on the analysis and model evaluation:

- **Regression Performance:** Ridge Regression performed slightly better than Linear Regression on the test dataset.
- **Productivity Prediction:** Ridge Regression achieved a test R² score of 0.1812.
- **Classification Performance:** Logistic Regression achieved an accuracy of approximately 68.33%.
- **Class Imbalance:** The target-met class represented approximately 73.10% of the observations.
- **Important Features:** Number of workers and SMV were among the important features identified by the models.
- **Hyperparameter Tuning:** Tuning did not improve the test F1-score of Logistic Regression.
- **Data Quality:** Missing WIP values were concentrated entirely in the finishing department.

These findings represent patterns and associations in the dataset, not proof of causation.

---

## ⚠️ Limitations

- The dataset contains 506 missing values in the WIP feature.
- All missing WIP observations belong to the finishing department.
- Median imputation and a missing-value indicator were used during preprocessing.
- Model performance is limited by the available dataset and selected features.
- Some operational variables may only become available during or after production, depending on the intended prediction time.
- Model coefficients indicate associations rather than causal effects.

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning and model evaluation |
| Google Colab | Development environment |

---

## 📂 Project Structure

```text
Productivity-Prediction/
│
├── 📁 screenshots/
│   └── model-results.png
│
├── 📄 garments_worker_productivity.csv
│
├── 📓 DS5_Linear_Logistic_Regression.ipynb
│
├── 📄 requirements.txt
│
└── 📄 README.md
```

*Update filenames and folders according to the files actually uploaded to your repository.*

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/PRAJITHAMARY/YOUR-REPOSITORY.git
```

### 2. Navigate to the Project Directory

```bash
cd YOUR-REPOSITORY
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

### 4. Activate the Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the productivity prediction notebook and execute the cells sequentially.

### 7. Load the Dataset

```python
import pandas as pd

df = pd.read_csv('/content/garments_worker_productivity.csv')
```

Update the file path according to your environment.

---

## 📚 Dataset Information

The project uses the **Productivity Prediction of Garment Employees** dataset.

- **Dataset Domain:** Garment Manufacturing
- **Total Observations:** 1,197
- **Total Features:** 15
- **Regression Target:** Actual Productivity
- **Classification Target:** Target Achievement

---

## 🚀 Future Enhancements

Potential improvements to extend this project:

- Experiment with additional regression algorithms.
- Explore advanced classification techniques.
- Improve model performance through feature selection.
- Investigate additional productivity-related features.
- Develop an interactive productivity dashboard.
- Explore model deployment using Streamlit or Flask.
- Compare model performance across different departments.

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Real-world dataset handling.
- Exploratory Data Analysis.
- Data cleaning and preprocessing.
- Feature engineering.
- Regression and classification.
- Machine learning pipelines.
- Feature scaling and encoding.
- Cross-validation and hyperparameter tuning.
- Model evaluation and interpretation.
- Data leakage prevention.

---


<div align="center">

## 👩‍💻 Author

### Prajitha Mary J

**Data Science | Machine Learning | Python**

[![GitHub](https://img.shields.io/badge/GitHub-PRAJITHAMARY-142B5E?style=for-the-badge&logo=github&logoColor=2EC4A6)](https://github.com/PRAJITHAMARY)

**Thank you for visiting my project!**

*Turning Data into Insights. Building Solutions with Machine Learning.*

</div>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:2EC4A6,50:167D83,100:142B5E&height=130&section=footer)
