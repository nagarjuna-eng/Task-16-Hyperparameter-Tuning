# AI & ML Internship – Task 16  
## Hyperparameter Tuning using GridSearchCV (Titanic Dataset)

---

### 📌 Project Overview

This project focuses on improving machine learning model performance through
**hyperparameter tuning**. Instead of using default model settings, different
parameter combinations are tested using **GridSearchCV** with cross-validation
to identify the best-performing configuration.

The Titanic dataset is used as a classification problem to predict passenger
survival.

---

### 📊 Dataset

- **Dataset Name:** Titanic – Machine Learning from Disaster  
- **Source:** Kaggle  
  https://www.kaggle.com/datasets/c/titanic  
- **File Used:** `train.csv`

The dataset contains passenger details such as class, gender, age, fare,
and survival status.

**Target Variable:**  
- `Survived` (0 = No, 1 = Yes)

---

### 🎯 Objective

- Train a baseline model
- Apply GridSearchCV for hyperparameter tuning
- Use cross-validation for reliable evaluation
- Compare default vs tuned model performance
- Analyze model generalization
- Visualize results using graphs and tables

---

### 🛠 Tools & Libraries Used

- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib & Seaborn
- Jupyter Notebook / VS Code

---

### 🔄 Workflow

1. Loaded the Titanic dataset
2. Selected important features
3. Handled missing values
4. Encoded categorical variables
5. Split dataset into training and testing sets
6. Applied feature scaling
7. Trained a default Random Forest model
8. Defined hyperparameter grid
9. Applied GridSearchCV with 5-fold cross-validation
10. Identified best parameter combination
11. Compared default and tuned model performance
12. Visualized results using tables and graphs

---

### 🤖 Model Used

- **Random Forest Classifier**

Hyperparameters tuned:
- `n_estimators`
- `max_depth`
- `min_samples_split`

---

### 📈 Evaluation Metrics

The models were evaluated using:

- **Accuracy**
- **Precision**
- **Recall**
- **F1-Score**

Cross-validation was used to ensure stable and reliable results.

---

### 📊 Visualizations Included

- Model accuracy comparison (Default vs Tuned)
- Cross-validation performance plots
- Confusion matrix heatmap
- Feature importance chart
- Correlation heatmap
- Data distribution plots

These visualizations help understand model performance and behavior clearly.

---

### ✅ Results

- GridSearchCV identified the optimal hyperparameter combination
- Tuned model achieved improved or stable performance
- Cross-validation ensured reliable model selection
- Overfitting was analyzed using train vs test accuracy
- Feature importance provided insights into influential variables

---

### 💡 Key Learnings

- Importance of hyperparameter tuning
- How GridSearchCV works with cross-validation
- Why default parameters may not give optimal performance
- Detecting overfitting using train vs test accuracy
- Interpreting feature importance in tree-based models

---

### 🔍 Why Hyperparameter Tuning Matters

Using default model settings may not produce the best results.
GridSearchCV systematically evaluates multiple parameter combinations
and selects the best one based on cross-validation performance.
This improves model reliability and generalization.

---

### 👤 Author

Nagarjun  
AI & ML Internship
