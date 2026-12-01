# Customer Churn Prediction

A machine learning project that predicts whether a telecom customer is likely to discontinue their subscription based on their demographic information, service usage and billing details.

## Overview

The objective of this project is to identify customers who are likely to churn and understand the factors that influence customer retention.

Multiple classification models are trained and evaluated to select a suitable model for churn prediction. The selected model is integrated into a Flask API with a simple web interface for making predictions.

## Dataset

The project uses the Telco Customer Churn dataset, which contains 7,043 customer records.

Some of the features used for prediction include:

- Customer tenure
- Monthly and total charges
- Contract type
- Internet service
- Payment method
- Subscription details

The target variable is `Churn`, which indicates whether a customer has discontinued their subscription.

## Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib
- Flask
- HTML, CSS and JavaScript
- Docker
- Pytest

## Methodology

1. Data cleaning and preprocessing
2. Exploratory data analysis
3. Feature encoding and scaling
4. Model training and cross-validation
5. Model comparison and threshold selection
6. Performance evaluation
7. API and web interface development

The models evaluated in this project include Logistic Regression, Random Forest and Gradient Boosting, along with a baseline Dummy Classifier.

## Model Results

Gradient Boosting was selected as the final model with a classification threshold of 0.35.

| Metric | Score |
|---|---:|
| Accuracy | 77.36% |
| Precision | 56.07% |
| Recall | 67.91% |
| F1-score | 61.43% |
| ROC-AUC | 0.8291 |

### Confusion Matrix

![Confusion Matrix](model/confusion_matrix.png)

### Feature Importance

![Feature Importance](model/feature_importance.png)

## Project Structure

    customer-churn-prediction/
    ├── app/                 # Flask API
    ├── data/                # Customer churn dataset
    ├── model/               # Trained model and evaluation results
    ├── my-website/           # Web interface
    ├── src/                 # Data preprocessing and model training
    ├── tests/               # API tests
    ├── .github/workflows/    # Automated testing workflow
    ├── Dockerfile
    ├── compose.yaml
    ├── requirements.txt
    └── README.md

## Getting Started

Clone the repository:

    git clone https://github.com/aditrs123/customer-churn-prediction.git
    cd customer-churn-prediction

Install the required dependencies:

    pip install -r requirements.txt

Train the model:

    python src/train.py

Start the Flask application:

    python -m app.app

## Running with Docker

The application can also be run using Docker Compose:

    docker compose up --build

- Web interface: http://localhost:8000
- Backend API: http://localhost:5001

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API status |
| GET | `/health` | Health check |
| POST | `/predict` | Customer churn prediction |

## Testing

Run the automated tests using:

    python -m pytest

## Future Improvements

- Improve model performance through hyperparameter tuning.
- Add more detailed model explanations using SHAP.
- Deploy the application to a cloud platform.
- Monitor model performance over time.

## Acknowledgements

- Telco Customer Churn dataset
- [Original project repository](https://github.com/yuvasri2807/customer-churn-prediction)
