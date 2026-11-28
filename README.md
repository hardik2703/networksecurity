# NetworkSecurity – End-to-End ML Project

## Overview
NetworkSecurity is an end-to-end Machine Learning project that automates the ML pipeline from data ingestion and validation to model training, evaluation, and deployment. The project integrates MLflow and DagsHub for experiment tracking and uses FastAPI, Docker, AWS, and GitHub Actions for automated deployment.

## Features
- Automated data ingestion and validation
- Data transformation and preprocessing
- Training and evaluation of multiple ML models
- Best model selection
- MLflow experiment tracking with DagsHub
- FastAPI-based prediction application
- Docker containerization
- AWS EC2 and Amazon ECR deployment
- CI/CD automation using GitHub Actions

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Scikit-learn | Machine Learning |
| Pandas, NumPy | Data processing |
| MLflow | Experiment tracking |
| DagsHub | Remote ML tracking |
| FastAPI | API development |
| Docker | Containerization |
| GitHub Actions | CI/CD automation |
| AWS EC2 | Application deployment |
| Amazon ECR | Docker image registry |

## ML Pipeline

1. **Data Ingestion** – Loads and splits the dataset.
2. **Data Validation** – Validates data quality and schema.
3. **Data Transformation** – Preprocesses and transforms data.
4. **Model Training** – Trains multiple ML algorithms.
5. **Model Evaluation** – Evaluates models using performance metrics.
6. **Model Tracking** – Logs experiments and metrics using MLflow and DagsHub.
7. **Deployment** – Deploys the application using Docker on AWS EC2.

## CI/CD Workflow

GitHub Actions automates the deployment process:

- Code pushed to GitHub triggers the workflow.
- Docker image is built.
- Image is pushed to Amazon ECR.
- EC2 self-hosted runner pulls the latest image.
- Previous container is replaced with the new version.
- Application is deployed automatically.

## Deployment Architecture

```text
GitHub → GitHub Actions → Docker Build
                              ↓
                         Amazon ECR
                              ↓
                      AWS EC2 Runner
                              ↓
                     Docker Container
                              ↓
                      FastAPI Application
```

## Local Setup

```bash
git clone https://github.com/hardiik2703/networksecurity.git
cd NetworkSecurity
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Learning Outcomes

# This project helped develop practical experience in:

# Building production-style Machine Learning pipelines.

# Designing modular Python applications.

# Data preprocessing and model evaluation.

# ML experiment tracking using MLflow.

# Remote ML experiment management using DagsHub.

# REST API development using FastAPI.

# Docker image creation and container deployment.

# AWS cloud infrastructure.

# Amazon ECR and EC2 integration.

# GitHub Actions automation.

# CI/CD implementation.

# Deployment and debugging of cloud-based ML applications.



## Author

**Hardik Kumar**  
B.Tech – Electrical & Electronics Engineering

GitHub: [hardik2703](https://github.com/hardik2703)
