# DropoutShield AI 🎓

### AI-Powered Student Dropout Prediction and Early Intervention System

DropoutShield AI is an intelligent, machine-learning-based platform designed to identify students who are at risk of dropping out of educational institutions. It analyzes academic, socio-economic, financial Constrants, and behavioral factors to predict dropout risks and support timely intervention.

The platform aims to help educational institutions make data-driven decisions, improve student retention, and provide personalized support to students who need it.

## 🎯 Project Objectives

- Predict student dropout risk using Machine Learning.
- Identify students who require early intervention.
- Analyze academic, socio-economic, financial, and behavioral factors.
- Provide explainable predictions using SHAP.
- Support institutional administrators, faculty members, and counselors.
- Enable data-driven decision-making to reduce student dropout rates.

## ✨ Key Features

- **Student Dropout Prediction:** Predicts the likelihood of students dropping out.
- **Risk Classification:** Identifies students based on their dropout risk.
- **Explainable AI:** Uses SHAP to explain the factors influencing predictions.
- **Student Monitoring:** Supports tracking of student information and risk indicators.
- **Early Intervention:** Helps faculty and counselors identify students requiring attention.
- **Role-Based Access:** Separate access for different institutional users.
- **Analytics Dashboard:** Presents student risk information and analytical insights.

## 🧠 Technologies Used

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Machine Learning | Python, XGBoost |
| ML API | FastAPI |
| Explainable AI | SHAP |
| Data Processing | Pandas, NumPy |
| Imbalanced Data Handling | SMOTE |

## 🏗️ System Architecture

The system consists of three major components:

1. **Frontend:** Provides the user interface and dashboards.
2. **Backend:** Handles authentication, application logic, and database operations.
3. **Machine Learning Service:** Processes student data and generates dropout risk predictions.

## 🔬 Machine Learning Approach

The project uses the XGBoost classification algorithm to predict student dropout risk.

The machine learning workflow includes:

1. Dataset collection and preprocessing.
2. Feature selection and engineering.
3. Handling class imbalance using SMOTE.
4. Training the XGBoost classification model.
5. Evaluating model performance.
6. Explaining predictions using SHAP.
7. Integrating the trained model through FastAPI.

### Dataset Information

- Dataset records: 2,000
- Features: 11
- Target: Student dropout prediction
- Reported dropout proportion: 8.45%

### Model Performance

The current experimental model reports:

- Accuracy: 94.5%
- ROC-AUC: 96.2%

*These are experimental project results and should be interpreted in the context of the dataset and evaluation methodology.*

## 👥 User Roles

- **Platform Administrator:** Manages the overall platform.
- **Institutional Administrator:** Manages institutional information and users.
- **Faculty:** Monitors student performance and risk indicators.
- **Counselor:** Supports at-risk students through intervention.

## 🚀 Project Purpose

The primary goal of DropoutShield AI is to transform traditional student monitoring into an intelligent, predictive, and proactive approach.

By identifying potential dropout risks early, the platform aims to help educational institutions take appropriate action and improve educational outcomes.

## 🔮 Future Enhancements

- Integration with real-time institutional data.
- Advanced student performance analytics.
- Personalized intervention recommendations.
- Automated notifications and alerts.
- Enhanced predictive models.
- Integration with multiple educational institutions.

## 👨‍💻 Project Status

Academic Final-Year Project – Development and Demonstration Phase.

## 📄 License

This project is developed for academic and educational purposes.
