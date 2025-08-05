# Customer Churn Prediction for a Telecommunications Company

## 1. Project Goal
The goal of this project is to build and evaluate a binary classification model that predicts customer churn. By identifying customers who are likely to stop using the service, the business can proactively offer them incentives to stay, thereby reducing revenue loss. This project demonstrates a complete, end-to-end machine learning workflow.

## 2. Dataset
This project uses the "Telco Customer Churn" dataset, which is publicly available on Kaggle. It contains 7,043 customer records with 21 features, including:
* **Demographic Information:** Gender, age range, and whether they have partners and dependents.
* **Account Information:** Tenure (how long they've been a customer), contract type, payment method, and monthly/total charges.
* **Services Subscribed:** Phone service, internet service, online security, tech support, etc.
* **Target Variable:** `Churn` (Yes/No).

## 3. Project Structure
```
customer-churn-prediction/
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── notebooks/
│   └── 1-data-exploration-and-modeling.ipynb
├── .gitignore
├── churn_model.joblib
├── README.md
└── requirements.txt
```

## 4. Setup and Installation
To run this project locally, clone the repository and install the required dependencies from `requirements.txt`.

```bash
# Clone the repository
git clone <your-github-repo-link-here>

# Navigate to the project directory
cd customer-churn-prediction

# Install the required packages
pip install -r requirements.txt
```

## 5. Execution
The entire analysis, from data loading and cleaning to model training and evaluation, is contained within the Jupyter Notebook:
`notebooks/1-data-exploration-and-modeling.ipynb`

## 6. Model and Results
A `RandomForestClassifier` was chosen for its high performance and robustness. The model was trained on 80% of the data and evaluated on the remaining 20%. To handle the class imbalance in the dataset, the `class_weight='balanced'` parameter was used.

The final model achieved the following performance on the unseen test set:

* **Overall Accuracy:** 79%
* **Classification Report for the 'Churn' Class:**
    * **Precision:** 0.64
    * **Recall:** 0.45
    * **F1-Score:** 0.53

These results indicate that when the model predicts a customer will churn, it is correct 64% of the time. Furthermore, it successfully identifies 45% of all customers who actually did churn, providing a valuable tool for targeted customer retention campaigns.

## 7. AWS Integration
To demonstrate professional cloud workflow practices, the following AWS services were used:
* **AWS S3 (Simple Storage Service):** The raw dataset and the final serialized model (`churn_model.joblib`) are stored in an S3 bucket. The project scripts can be configured to load these assets directly from the cloud.
* **Next Steps:** For a production environment, the model could be deployed as a real-time prediction endpoint using **