# Loan Approval Prediction using Machine Learning

## 📌 Project Overview
This project aims to predict whether a loan application will be approved or not using machine learning techniques. The model is trained on historical loan data and provides predictions for unseen applicants.

---

## 🎯 Problem Statement
Financial institutions need to assess loan applications efficiently. This project builds a predictive model to automate loan approval decisions based on applicant details.

---

## 📊 Dataset Features
- Loan_ID
- Gender
- Married
- Dependents
- Education
- Self_Employed
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Credit_History
- Property_Area

---

## ⚙️ Tech Stack
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost

---

## 🔍 Workflow
1. Data Cleaning & Preprocessing  
2. Handling Missing Values  
3. Exploratory Data Analysis (EDA)  
4. Feature Engineering & Encoding  
5. Model Building (XGBoost)  
6. Model Evaluation (Accuracy, AUC)  
7. Prediction on Test Data  
8. Submission File Generation  

---

## 🤖 Model Used
- XGBoost Classifier

---

## 📈 Results
- Achieved strong predictive performance using XGBoost
- Evaluated using Accuracy and ROC-AUC score
- Generated final prediction file (`final_submission.csv`)

---

## 📁 Project Structure

├── data/
│ ├── train_one.csv
│ ├── test.csv
├── notebooks/
│ ├── Visualizations.ipynb
│ ├── Machine Learning.ipynb
├── final_submission.csv
├── requirements.txt
└── README.md


---


## 🚀 How to Run

pip install -r requirements.txt
jupyter notebook

## 💡 Key Insights

Credit history is a strong predictor of loan approval
Applicant income and loan amount are positively correlated
Property area and education level influence approval rates

## 📌 Conclusion

The project successfully demonstrates an end-to-end machine learning pipeline for loan approval prediction and highlights the effectiveness of XGBoost in classification problems.
