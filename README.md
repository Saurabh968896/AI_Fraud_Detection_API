**🛡️ AI Fraud Detection API**
Production-ready Machine Learning Fraud Detection system built with FastAPI, Docker, and deployed publicly.

**🚀 Project Overview**
ai-fraud-detection-api is a production-style machine learning project that:
Trains and compares multiple ML models for fraud detection
Handles highly imbalanced financial transaction data
Selects the best-performing model based on ROC-AUC and PR metrics
Deploys the model as a public REST API using FastAPI
Containerizes the application with Docker
Publishes the live API on Render (Free Tier)
This project is designed following real-world ML engineering practices, not just notebook experimentation.

**🎯 Problem Statement**

Fraud detection is a classic imbalanced classification problem, where:
0 → Normal transaction
1 → Fraudulent transaction
Fraud cases ≈ 0.17% of total data

**The challenge is to build a system that:**
Maximizes fraud detection recall
Maintains strong ROC-AUC performance
Handles extreme class imbalance properly

**Separation of concerns:**
training/ → ML experimentation & model selection
app/ → Inference & API layer
models/ → Production artifacts only

**🧠 Machine Learning Approach**

**The system compares three models:**
Logistic Regression (with class_weight='balanced')
Random Forest (with class weight handling)
XGBoost (with scale_pos_weight)

Handling Class Imbalance

Stratified train-test split

Class weighting strategy

ROC-AUC as primary metric

Precision-Recall evaluation

Evaluation Metrics

ROC-AUC (Primary metric)

Precision

Recall

F1-Score

Confusion Matrix

Best model selected based on:

Highest ROC-AUC

Strong recall for fraud class

**⚙️ API Design**
Built using FastAPI

**Endpoints:**

GET /
Health check endpoint.
POST /predict
Accepts transaction features as JSON.

**Input:**

{
  "features": [0.12, -1.32, 0.44, ...]
}

**Output:**

{
  "fraud_probability": 0.87,
  "prediction": 1
}

Swagger UI available at:

/docs
🐳 Docker Support

The application is fully containerized.

**To build locally:**

docker build -t fraud-api .

**To run:**

docker run -p 8000:8000 fraud-api
☁️ Deployment (Planned)

**The API will be deployed publicly on:**

Render (Free Tier)

Docker-based deployment

Public Swagger documentation

**Live URL will be added after deployment.**

📊 Dataset

Kaggle: Credit Card Fraud Detection

Transactions made by European cardholders

PCA-transformed features (V1–V28)

Highly imbalanced dataset

**Dataset file:**

data/creditcard.csv

**🛠️ Tech Stack**

Python
Scikit-learn
XGBoost
FastAPI
Docker
Uvicorn
Joblib
Render (Deployment)

**🏗️ Development Roadmap**
 Dataset validation & preprocessing
 Model training pipeline
 Model comparison report
 Save best model
 FastAPI integration
 Dockerization
 Render deployment
 Add CI/CD
 Add logging & monitoring


**This project demonstrates:**
Handling imbalanced ML problems
Model comparison & evaluation
Production ML pipeline structure
REST API development
Docker containerization
Cloud deployment

**👨‍💻 Author
Saurabh Pandey**
