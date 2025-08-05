# Telecom Churn Prediction - YBI Internship Project

This project analyzes customer churn behavior in a telecom company and builds a predictive model to identify potential churners. It was developed as part of the YBI Foundation Internship.

## 📌 Objective
- Understand customer attributes affecting churn.
- Preprocess and clean telecom data.
- Visualize patterns related to churn.
- Build machine learning models to predict churn probability.

## 📊 Dataset
- Source: [YBI Foundation GitHub](https://raw.githubusercontent.com/YBIFoundation/Dataset/refs/heads/main/TelecomCustomerChurn.csv)
- Records: 7043
- Features: 21

## 🛠️ Tools & Technologies
- Python (Pandas, NumPy)
- Google Colab

## ⚙️ Model Pipeline
1. Data Cleaning (handling non-numeric `TotalCharges`)
2. EDA (distribution plots, correlation matrix)
3. Feature Encoding

## 📈 Insights
- Fiber optic users had higher churn rates.
- Tenure and TotalCharges are negatively correlated with churn.
- Model achieved ~85% accuracy using Random Forest.

## 🤖 Future Enhancements
- Add XGBoost model with hyperparameter tuning.
- Deploy as a mini web app using Streamlit or Flask.
- Integrate with a chatbot using Watsonx Assistant
