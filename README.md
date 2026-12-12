# Pima Diabetes Prediction

[![Live Demo](https://img.shields.io/badge/Live-Demo-0f766e?style=for-the-badge)](https://pima-diabetes-prediction.onrender.com)
[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge)](LICENSE)

A web-based machine learning application that estimates the likelihood of diabetes from eight common diagnostic measurements. The project combines exploratory data analysis, a Random Forest classifier, a Flask interface, and a Dockerized deployment workflow.

**Live application:** https://pima-diabetes-prediction.onrender.com

> **Medical disclaimer:** This project is for educational and demonstration purposes only. It is not a medical diagnosis and must not replace advice from a qualified healthcare professional.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Model Details](#model-details)
- [Dataset](#dataset)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Running with Docker](#running-with-docker)
- [Prediction Inputs](#prediction-inputs)
- [Project Structure](#project-structure)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## Overview

The Pima Indians Diabetes Prediction project allows a user to enter clinical measurements and receive a binary prediction:

- **Negative (Non-Diabetic)**
- **Positive (Diabetic)**

The user interface is implemented in HTML/CSS and served by Flask. Submitted values are converted to a NumPy array, passed to a serialized Scikit-learn Random Forest model, and displayed in the browser with a clear success, warning, or error state.

## Features

- Responsive web form for eight diagnostic variables
- Real-time client-to-server prediction
- Random Forest model trained with balanced class weights
- Sample-data button for quick testing
- Reset action to clear the form and previous result
- Input ranges and units displayed with each field
- Docker support for consistent local and cloud deployments
- Gunicorn-based production server configuration

## How It Works

```text
User browser
    |
    | POST /predict
    v
Flask application (app.py)
    |
    | Eight numeric values
    v
Random Forest model (.pickle)
    |
    | 0 = Non-Diabetic
    | 1 = Diabetic
    v
Jinja-rendered result
```

1. The user enters the required clinical values in the web form.
2. Flask reads the submitted form fields and converts them to floats.
3. The values are arranged in the model's training order.
4. The serialized model predicts the outcome.
5. The result is rendered as **Positive (Diabetic)** or **Negative (Non-Diabetic)**.

## Model Details

The development and evaluation workflow is documented in [`Pima_Diabetes.ipynb`](Pima_Diabetes.ipynb).

| Property | Value |
|---|---|
| Algorithm | Random Forest Classifier |
| Estimator count | 500 |
| Class handling | `class_weight="balanced"` |
| Random seed | 42 |
| Train/test split | 80% / 20% |
| Test set | 146 records |
| Accuracy | 77% |
| ROC-AUC | 0.8567 |
| Feature count | 8 |

The notebook reports the following held-out test results:

| Outcome | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Non-Diabetic (`0`) | 0.86 | 0.79 | 0.82 | 99 |
| Diabetic (`1`) | 0.62 | 0.72 | 0.67 | 47 |

These results describe the evaluated test split and should not be interpreted as guaranteed real-world diagnostic performance.

### Training Summary

The analysis notebook:

- Loads the Pima dataset into a Pandas DataFrame
- Replaces physiologically impossible zero values in selected clinical columns with `NaN`
- Performs exploratory data analysis and outlier handling
- Splits the cleaned data with a fixed random seed
- Trains a balanced Random Forest classifier
- Evaluates accuracy, precision, recall, F1-score, confusion matrix, and ROC-AUC
- Exports the trained classifier to `Pima_Indians_Diabetes_model.pickle`

The Flask application loads the exported classifier at startup and does not require retraining.

## Dataset

The project uses the Pima Indians Diabetes Database, commonly distributed as `diabetes.csv`.

- 768 records
- 8 predictor variables
- 1 binary target variable
- 500 non-diabetic records
- 268 diabetic records

Data source: [Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)

## Technology Stack

| Category | Technology |
|---|---|
| Language | Python |
| Machine learning | Scikit-learn |
| Data analysis | Pandas, NumPy |
| Notebook analysis | Jupyter, Matplotlib, Seaborn |
| Web framework | Flask |
| Template engine | Jinja |
| Production server | Gunicorn |
| Containerization | Docker |
| Deployment | Render |

## Getting Started

### Prerequisites

- Python 3.9 or newer
- pip
- Git

### Local Setup

```powershell
git clone https://github.com/Tharmeem1999/Pima_Diabetes_Prediction.git
cd Pima_Diabetes_Prediction

py -m venv .venv
.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r requirements.txt

python app.py
```

Open http://127.0.0.1:5000 in a browser.

For a Unix-like shell, activate the environment with:

```bash
source .venv/bin/activate
```

## Running with Docker

Build the application image:

```bash
docker build -t pima-diabetes-prediction .
```

Run the container:

```bash
docker run --rm -p 5000:5000 -e PORT=5000 pima-diabetes-prediction
```

Open http://localhost:5000.

The container runs the Flask application through Gunicorn with four workers.

## Prediction Inputs

| Feature | Form field | Unit |
|---|---|---|
| Pregnancies | `pregnancies` | Count |
| Plasma glucose | `glucose` | mg/dL |
| Diastolic blood pressure | `bloodpressure` | mm Hg |
| Triceps skin-fold thickness | `skinthickness` | mm |
| 2-hour serum insulin | `insulin` | µU/mL |
| Body mass index | `bmi` | kg/m² |
| Diabetes pedigree function | `dpf` | Score |
| Age | `age` | Years |

The browser form provides basic HTML validation and useful unit hints. The server currently converts submitted values and relies on the model for inference.

## Project Structure

```text
Pima_Diabetes_Prediction/
├── app.py                                      # Flask routes and prediction logic
├── Pima_Diabetes.ipynb                         # Data analysis and model training
├── Pima_Indians_Diabetes_model.pickle          # Serialized Random Forest model
├── diabetes.csv                                # Pima Indians Diabetes dataset
├── requirements.txt                            # Python dependencies
├── Dockerfile                                  # Container build configuration
├── LICENSE                                     # Apache License 2.0
├── README.md                                   # Project documentation
└── templates/
    └── index.html                              # Responsive prediction interface
```

## Deployment

The repository is configured for Docker-based deployment:

1. Build the image from the root `Dockerfile`.
2. Install dependencies from `requirements.txt`.
3. Start Gunicorn with `app:app`.
4. Bind Gunicorn to `0.0.0.0:$PORT`, where the hosting platform supplies `PORT`.

Example Render configuration:

- **Environment:** Docker
- **Docker build context:** Repository root
- **Port:** Supplied through the platform `PORT` environment variable

## Screenshots

<img width="930" height="941" alt="Screenshot 2026-12-12 192140" src="https://github.com/user-attachments/assets/59763b0d-96d2-400a-833a-f68b174b33d7" />
<img width="937" height="1017" alt="Screenshot 2026-12-12 192301" src="https://github.com/user-attachments/assets/5b065a71-4089-4fb0-b2f4-8b279aeda376" />

## License

This project is licensed under the [Apache License 2.0](LICENSE).

## Acknowledgments

- Pima Indians Diabetes dataset from the UCI Machine Learning Repository
- Scikit-learn and the Python data science ecosystem
- Flask and Gunicorn
- Render for application hosting
