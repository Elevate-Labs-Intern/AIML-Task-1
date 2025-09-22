# Task 1: Data Cleaning & Preprocessing  

## 📌 Objective  
The goal of this task is to learn how to **clean and prepare raw data** for Machine Learning models.  
We use the **Titanic dataset** to practice data cleaning, handling missing values, encoding categorical variables, scaling numerical features, and outlier removal.

---

## 🛠️ Tools & Libraries  
- Python 3  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 📂 Dataset  
We use the **Titanic dataset**:  
- On Kaggle: [Titanic: Machine Learning from Disaster](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
- Or via GitHub:  
  ```python
  import pandas as pd
  url = "https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv"
  df = pd.read_csv(url)
