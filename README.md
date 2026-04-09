# TripleTen Sprint 8 Project – Supervised Learning: Customer Churn Prediction

This is one of the major supervised machine learning projects I completed in the TripleTen Data Science program. It focused on building a classification model to help a bank identify customers who are likely to leave, allowing the company to take proactive retention measures.

---

# Beta Bank Churn Prediction

Beta Bank noticed that many customers were gradually leaving the service. Since retaining existing customers is more cost‑effective than acquiring new ones, the bank wants to predict which clients are at risk of churning.

The goal of this project was to build a **supervised classification model** that predicts whether a customer will leave the bank soon, using demographic data and behavioral features.

---

# The Data

The dataset contains customer information, account activity, and product usage. Each row represents one customer, along with a target label indicating whether they exited the bank.

The data was provided by TripleTen.

### Columns

- **RowNumber** — index of the row  
- **CustomerId** — unique customer identifier  
- **Surname** — customer’s last name  
- **CreditScore** — credit score value  
- **Geography** — customer’s country  
- **Gender** — male or female  
- **Age** — customer’s age  
- **Tenure** — number of years the customer has been with the bank  
- **Balance** — account balance  
- **NumOfProducts** — number of bank products used  
- **HasCrCard** — whether the customer has a credit card  
- **IsActiveMember** — whether the customer is an active member  
- **EstimatedSalary** — estimated annual salary  
- **Exited** — target variable:  
  - `1` → customer left the bank  
  - `0` → customer stayed  

---

# The Process

### 1. Data Preparation
- Checked for missing values and duplicates.  
- Encoded categorical features.  
- Scaled numerical features where appropriate.

### 2. Train/Validation/Test Split
- Split the dataset into training, validation, and test sets.  
- Ensured the target distribution remained consistent across splits.

### 3. Baseline Model
- Trained initial models without addressing class imbalance.  
- Evaluated baseline F1 score and AUC‑ROC.

### 4. Handling Class Imbalance
Applied multiple imbalance‑handling techniques, including:
- Class weighting  
- Upsampling  
- Downsampling  
- SMOTE (optional depending on approach)

### 5. Model Training and Tuning
Trained and tuned several models, including:
- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  
- Gradient Boosting (optional depending on experimentation)

Hyperparameters were optimized using validation F1 score.

### 6. Model Evaluation
- Compared models using F1 score and AUC‑ROC.  
- Selected the model with the strongest performance and generalization.  
- Evaluated final model on the test set to confirm stability.

### 7. Sanity Check
Verified that the model was not overfitting and behaved logically across different customer profiles.

---

# Results

The final model achieved an F1 score that met the project requirement of **≥ 0.59**, along with a strong AUC‑ROC score that confirmed reliable separation between churners and non‑churners.

This project strengthened my understanding of:
- Handling imbalanced datasets  
- Model tuning and hyperparameter optimization  
- Evaluating classification models using F1 and AUC‑ROC  
- Building reproducible machine learning workflows  
- Communicating results clearly and effectively  

Please refer to the Jupyter Notebook in this repository for the full workflow, code, and analysis.
