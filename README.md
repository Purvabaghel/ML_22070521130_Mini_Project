# 📘 Machine Learning Coursework – Mini-Project

**Notebook:** `22070521130_ML_CA1.ipynb`  
**Author:** Purva Baghel 22070521130 

---

## 📄 Overview

This repository contains the implementation and analysis for **Machine Learning CA-1**, covering essential ML algorithms and data-preprocessing techniques. The notebook walks through loading a dataset, handling missing values, visualizing distributions, applying ML models, and evaluating their performance.

The goal of this coursework is to demonstrate understanding of:

- Data cleaning  
- Exploratory data analysis (EDA)  
- Feature preprocessing  
- Training classical ML models  
- Interpreting results  

---

## 🧰 Technologies Used

- **Python 3**
- **Jupyter Notebook**
- **NumPy, Pandas**
- **Matplotlib / Seaborn**
- **Scikit-learn**

---

## 📂 Contents of the Notebook

### 1️⃣ Importing Libraries
All required libraries for data processing, visualization, and model building are imported.

---

### 2️⃣ Loading the Dataset
- Dataset loaded using `pandas.read_csv()`
- Displays:
  - First few rows  
  - Shape  
  - Data types  
  - Summary statistics  

---

### 3️⃣ Handling Missing Values

Techniques used:

- Checking missing values (`isnull().sum()`)
- Filling missing values using:
  - Mean / Median / Mode imputation
  - KNN Imputation (if applied)
- Dropping irrelevant or empty rows/columns if necessary.

---

### 4️⃣ Exploratory Data Analysis (EDA)

Includes:

- Univariate plots (histogram, boxplot)
- Bivariate plots (scatterplot, pairplot)
- Correlation heatmap

Helps understand data distribution, skewness, and relationships.

---

### 5️⃣ Feature Engineering / Scaling

Steps may include:

- Label encoding  
- One-hot encoding  
- Standardization or normalization (MinMaxScaler / StandardScaler)  

---

### 6️⃣ Machine Learning Models Implemented

Typically includes:

- ✔ Logistic Regression  
- ✔ Decision Tree Classifier  
- ✔ Random Forest Classifier  
- ✔ KNN Classifier  
- ✔ Naive Bayes  
- ✔ PCA (for dimensionality reduction)  
- ✔ K-Means Clustering (if unsupervised tasks included)

Each model includes:

- Training the model  
- Prediction on test data  
- Evaluation using accuracy, confusion matrix, classification report  

---

### 7️⃣ Results & Discussion

Covers:

- Final model accuracies  
- Best-performing algorithm  
- PCA/clustering insights  
- Limitations and future improvements  

---

## ▶️ How to Run the Notebook

### 1. Clone the Repository
```bash
git clone <repository-link>
cd <folder-name>
```
### 2. Install Dependencies
```bash
pip install -r requirements.txt
```
### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```
## 📊 Sample Outputs (Optional)

You may include:

- Accuracy comparison table
- Confusion matrices
- Result visualizations

---

## 🏁 Conclusion

This notebook demonstrates a complete end-to-end machine learning workflow, from data preprocessing to model training and evaluation. It reflects fundamental ML practices suitable for academic coursework and introductory machine-learning projects.
