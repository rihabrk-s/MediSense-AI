# MediSense-AI-Predictive-Healthcare-Insights-with-MLOps
An end-to-end open-source project demonstrating how artificial intelligence can help predict potential health risks using patient data  fully automated through modern MLOps and DevOps tools.


## 1. Overview

**MediSense AI** is a machine learning project designed to predict patient health conditions such as heart disease or diabetes risk based on clinical data.
It combines **AI**, **Data Engineering**, and **DevOps** to demonstrate how predictive analytics can be deployed, monitored, and scaled in a healthcare context.

This project aims to illustrate the integration of a complete MLOps workflow — from data preprocessing and model training to deployment, monitoring, and continuous integration.

---

## 2. Objectives

* Develop a classification model to predict patient health risk.
* Build a data pipeline that cleans and processes patient data automatically.
* Deploy the trained model as an API using FastAPI or Flask.
* Implement CI/CD pipelines for automated testing and deployment.
* Monitor system health and model performance using Prometheus and Grafana.

---

## 3. Architecture

```
                 ┌────────────────────┐
                 │   Patient Dataset  │
                 └────────┬───────────┘
                          │
                          ▼
                 ┌────────────────────┐
                 │ Data Preprocessing │  ← Python, Pandas
                 └────────┬───────────┘
                          │
                          ▼
                 ┌────────────────────┐
                 │   Model Training   │  ← Scikit-learn, TensorFlow
                 └────────┬───────────┘
                          │
                          ▼
                 ┌────────────────────┐
                 │   Model Registry   │  ← MLflow / Versioning
                 └────────┬───────────┘
                          │
                          ▼
                 ┌────────────────────┐
                 │   API Deployment   │  ← FastAPI + Docker
                 └────────┬───────────┘
                          │
                          ▼
                 ┌────────────────────┐
                 │ Monitoring System  │  ← Prometheus + Grafana
                 └────────────────────┘
```

---

## 4. Tech Stack

| Category             | Tools                             |
| -------------------- | --------------------------------- |
| Data                 | Pandas, NumPy, PostgreSQL         |
| Machine Learning     | Scikit-learn, TensorFlow, XGBoost |
| API                  | FastAPI / Flask                   |
| MLOps                | MLflow, Docker, GitHub Actions    |
| Monitoring           | Prometheus, Grafana               |
| Dashboard (optional) | Streamlit                         |
| Version Control      | Git, GitHub                       |

---

## 5. Project Structure

```
MediSense-AI/
│
├── data/
│   ├── raw/
│   ├── processed/
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Model_Training.ipynb
│
├── src/
│   ├── data_preprocessing.py
│   ├── train_model.py
│   ├── inference_api.py
│
├── docker/
│   ├── Dockerfile
│   ├── docker-compose.yml
│
├── .github/workflows/
│   ├── ci-cd.yml
│
├── tests/
│   ├── test_model.py
│   ├── test_api.py
│
├── dashboard/
│   ├── app.py
│
└── README.md
```

---

## 6. Dataset Example

You can use any public dataset from [Kaggle](https://www.kaggle.com/), such as:

* [Heart Disease UCI Dataset](https://www.kaggle.com/ronitf/heart-disease-uci)
* [Diabetes Prediction Dataset](https://www.kaggle.com/datasets/mathchi/diabetes-data-set)

Each dataset typically includes clinical attributes such as:

* Age
* Gender
* Blood Pressure
* Cholesterol
* Glucose Level
* BMI
* Target (0 = Healthy, 1 = At Risk)

---

## 7. Machine Learning Workflow

1. **Exploratory Data Analysis (EDA)**
   Analyze distributions, correlations, and missing data.

2. **Feature Engineering**
   Scaling, encoding, and feature selection (optionally PCA).

3. **Model Training**
   Train and compare multiple models (Logistic Regression, RandomForest, XGBoost).
   Evaluate using accuracy, F1-score, and ROC-AUC.

4. **Model Saving**
   Save the best model as a `.pkl` file or register it via MLflow.

5. **Inference API**
   Deploy the model using FastAPI.
   Endpoint: `POST /predict` → returns health risk prediction.

---

## 8. DevOps / MLOps Workflow

1. **Containerization**
   Package the application with Docker for reproducible builds.

2. **CI/CD**
   Automate testing and deployment using GitHub Actions.

3. **Monitoring**
   Track API uptime and metrics with Prometheus.
   Visualize performance on Grafana dashboards.

4. **Model Versioning**
   Use MLflow to track model versions, parameters, and metrics.

---

## 9. Quick Start (Local Setup)

```bash
# Clone repository
git clone https://github.com/rihabkroumi/MediSense-AI.git
cd MediSense-AI

# Create and activate environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt

# Run API
uvicorn src.inference_api:app --reload
```

Access the API documentation at: `http://127.0.0.1:8000/docs`

---

## 10. Results Example

| Model               | Accuracy | F1-score | ROC-AUC |
| ------------------- | -------- | -------- | ------- |
| Logistic Regression | 0.85     | 0.83     | 0.87    |
| RandomForest        | 0.90     | 0.88     | 0.91    |
| XGBoost             | 0.92     | 0.90     | 0.93    |

---

## 11. Future Improvements

* Cloud deployment (Azure, Render, or GCP)
* Real-time streaming with Kafka
* Interactive patient dashboard (Streamlit)
* Model explainability with SHAP or LIME
* API security with JWT authentication

---

## 12. Author

**Rihab Kroumi**
Second-year student in Informatics and Management of Systems (ESITH)
Interested in Artificial Intelligence, Data, and Cybersecurity
Open to collaborative projects and internships.
