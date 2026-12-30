# MediNEX-AI-
– Multi-Disease Risk Assessment Using Machine Learning

## 1. Project Title

**MediNEX AI – An AI-Based Multi-Disease Risk Assessment System**

## 2. Problem Statement

Chronic diseases such as Chronic Kidney Disease (CKD), Diabetes, and Cardiovascular Disease are major health concerns. Identifying possible risks at an early stage can help people understand when further medical evaluation may be needed.

However, analyzing different medical parameters and identifying patterns related to multiple diseases can be challenging.

Diagnova AI aims to develop a machine learning-based platform that analyzes user-provided clinical parameters and provides preliminary risk estimates for three diseases: CKD, Diabetes, and Cardiovascular Disease.

The system will also display prediction probabilities and explain which input parameters influenced its predictions.

## 3. Project Requirements

### A. Software Requirements
- Python 3.10 or above
- FastAPI – Backend development
- Scikit-learn – Machine learning models
- Pandas and NumPy – Data processing
- Joblib – Model storage
- HTML, CSS and JavaScript – Frontend development
- Uvicorn – Running the backend server

### B. Dataset Requirements
The project requires three labelled datasets:

1. **CKD Dataset:** Contains parameters such as age, blood pressure, blood glucose, serum creatinine and hemoglobin.
2. **Diabetes Dataset:** Contains parameters such as glucose, BMI, age, blood pressure and insulin.
3. **Heart Disease Dataset:** Contains parameters such as age, cholesterol, chest pain type, blood pressure and maximum heart rate.

### C. Functional Requirements
- Provide separate assessment forms for all three diseases.
- Accept clinical parameters as input.
- Check whether the entered data is valid.
- Generate machine learning-based predictions.
- Display estimated prediction probabilities.
- Show understandable risk categories.
- Explain which input parameters influenced the prediction.
- Display model performance results.
- Provide sample data for testing.

### D. Machine Learning Requirements
- Collect and clean the datasets.
- Handle missing and incorrect data.
- Preprocess and prepare input features.
- Train separate machine learning models for each disease.
- Compare algorithms such as Logistic Regression, Decision Tree and Random Forest.
- Evaluate models using accuracy, precision, recall, F1-score and ROC-AUC.
- Save trained models for future predictions.
- Implement explainable AI techniques.

## 4. Proposed Solution

MedineX AI will provide a single platform containing three independent machine learning models for CKD, Diabetes and Cardiovascular Disease.

The system will work in the following way:

1. **Data Collection:** Collect publicly available labelled datasets for all three diseases.

2. **Data Preprocessing:** Clean the datasets, handle missing values and prepare the data for training.

3. **Model Training:** Train separate machine learning models for each disease.

4. **Model Evaluation:** Test the models using standard performance metrics and select suitable models.

5. **Prediction:** Allow users to enter clinical parameters through disease-specific forms.

6. **Risk Estimation:** Generate predicted outcomes and model-estimated probabilities.

7. **Explainable AI:** Show which input parameters influenced each prediction.

8. **Web Application:** Connect the machine learning models to a user-friendly interface using FastAPI and frontend technologies.

9. **Result Display:** Present prediction results, estimated probabilities, explanations and model performance.

## 5. Expected Outcome

A working experimental web application that can:
- Assess potential risk patterns for three chronic diseases.
- Generate separate machine learning predictions.
- Display estimated probabilities and risk categories.
- Explain the factors influencing predictions.
- Demonstrate the use of machine learning and explainable AI in healthcare research.

## 6. Limitations.
Diagnova AI is an experimental research project, not a medical diagnostic system. Its predictions are based on public datasets and may not reflect an individual's actual health condition. Results should not be used to make medical or treatment decisions. Professional medical evaluation is always necessary
