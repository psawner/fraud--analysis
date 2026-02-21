# Credit Card Fraud Detection System

An end-to-end Machine Learning project that detects fraudulent credit card transactions using multiple classification models.  
The final deployed model is **XGBoost**, selected based on performance comparison and recall optimization.

---
## 🚀 Live Demo

🔗 Deployed Application:  
https://fraud-analysis-fvq5.onrender.com

---

## Project Overview

Credit card fraud detection is a highly imbalanced binary classification problem where fraudulent transactions represent less than 1% of total data.

This project demonstrates:

- Training and evaluation of multiple ML models
- Handling extreme class imbalance
- Model comparison using appropriate metrics
- Deployment using Streamlit
- Real-time fraud prediction from uploaded datasets

---

## Dataset Information

- Source: Kaggle Credit Card Fraud Detection Dataset  
- Total Transactions: 284,807  
- Fraud Cases: 492 (~0.17%)  
- Features:
  - `Time`
  - `V1` – `V28` (PCA-transformed anonymized features)
  - `Amount`
  - `Class` (Target variable)

> Note: Original features are anonymized due to confidentiality.

---

## Models Trained

The following models were trained and evaluated:

- Logistic Regression  
- Random Forest   
- XGBoost (Final Selected Model)

### Evaluation Metrics Used

- Accuracy  
- Precision  
- Recall  
- F1-Score  
- ROC-AUC Score  
- Confusion Matrix  

Since the dataset is highly imbalanced, **Recall and F1-score were prioritized over accuracy.**

---

## Final Model: XGBoost

XGBoost was selected because:

- Strong performance on imbalanced datasets  
- Higher fraud detection recall  
- Better generalization  
- Efficient gradient boosting implementation  

Class imbalance was handled using:

- scale_pos_weight



The trained model is saved using `joblib` and deployed in the Streamlit application.

---

## Web Application (Streamlit)

The application allows users to:

- Upload transaction CSV files  
- Automatically validate required features  
- Generate fraud predictions  
- View fraud probability scores  
- Visualize Fraud vs Non-Fraud distribution  
- Download prediction results  

---

## Project Structure

```
Fraud Analysis/
│
├── notebooks/
│   └── fraudD.ipynb
├── models/
│   └── xgb_pipeline.pkl
├── app.py
├── requirements.txt
└── README.md
```


---

## Installation & Running Locally

### Clone the Repository

git clone https://github.com/psawner/fraud--analysis


### Install Dependencies

pip install -r requirements.txt


### Run the Application

streamlit run app.py


---

## Requirements
- pandas
- numpy
- matplotlib
- scikit-learn
- xgboost
- imbalanced-learn
- joblib
- Streamlit
- Render (Deployment)



---

## Key Concepts Demonstrated

- Handling imbalanced classification problems  
- Model evaluation beyond accuracy  
- Feature schema alignment for deployment  
- Pipeline serialization with joblib  
- Debugging model deployment issues  
- Building ML web applications  

---


