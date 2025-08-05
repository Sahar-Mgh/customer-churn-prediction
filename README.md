# Customer Churn Prediction: A Machine Learning Journey

![Python](https://img.shields.io/badge/python-v3.8+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-v1.0+-orange.svg)
![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)
![Status](https://img.shields.io/badge/status-production--ready-green.svg)

## 🎯 Project Overview

**Business Problem:** Customer churn is one of the most critical challenges facing telecommunications companies. When customers leave ("churn"), companies lose not only their monthly revenue but also the significant cost of acquiring that customer in the first place.

**Objective:** Build a machine learning model that can predict which customers are likely to churn, enabling proactive retention strategies and reducing revenue loss.

**Key Innovation:** This project demonstrates a systematic approach to model improvement in a single, comprehensive notebook, showcasing the complete journey from baseline model (45% recall) to optimized performance through strategic hyperparameter tuning.

## 📊 Dataset

The project uses the **Telco Customer Churn** dataset containing 7,043 customer records with 21 features:

- **Demographic Information:** Gender, senior citizen status, partner/dependent information
- **Account Information:** Tenure, contract type, payment method, monthly/total charges  
- **Services:** Phone service, internet service, online security, tech support, streaming services
- **Target Variable:** Churn (Yes/No) - 26.5% churn rate

## 🏗️ Project Structure

```
customer-churn-prediction/
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── notebooks/
│   └── churn_prediction_story.ipynb         # 📈 Complete ML journey & analysis
├── src/                                     # 📁 Source code (future modularization)
├── venv/                                    # 🐍 Virtual environment
├── .gitignore
├── README.md
└── requirements.txt
```

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Jupyter Notebook/Lab

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/customer-churn-prediction.git

# Navigate to project directory
cd customer-churn-prediction

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start Jupyter
jupyter lab
```

### Running the Analysis

Open and run the main notebook: `notebooks/churn_prediction_story.ipynb`

This single, comprehensive notebook contains the complete machine learning journey:
- Data exploration and quality analysis
- Baseline model development  
- Systematic hyperparameter tuning
- Model comparison and business impact analysis
- Feature importance and model interpretation
- Production-ready model deployment

## 🧠 Machine Learning Approach

### 1. Exploratory Data Analysis
- **Class Imbalance Discovery:** 73.5% No Churn vs 26.5% Churn
- **Key Business Insights:**
  - Month-to-month contracts have 42% churn rate vs 11-15% for longer contracts
  - New customers (0-6 months) are most vulnerable to churn
  - High-tenure customers show strong loyalty patterns

### 2. Baseline Model Development
- **Algorithm:** Random Forest Classifier with default parameters
- **Preprocessing:** StandardScaler for numerical features, OneHotEncoder for categorical
- **Class Imbalance Handling:** `class_weight='balanced'`
- **Initial Results:** 79% accuracy, but only 45% recall for churn class

### 3. Systematic Model Improvement
- **Strategy:** Hyperparameter tuning with RandomizedSearchCV
- **Optimization Target:** Recall (business priority: catch churning customers)
- **Cross-Validation:** 5-fold CV for reliable performance estimates
- **Search Space:** 50 parameter combinations across 6 hyperparameters

## 📈 Results & Business Impact

### Performance Comparison

| Metric | Baseline Model | Tuned Model | Improvement |
|--------|----------------|-------------|-------------|
| **Overall Accuracy** | 79.0% | 80.5%* | +1.5% |
| **Churn Precision** | 64.0% | 67.2%* | +3.2% |
| **Churn Recall** | 45.0% | 62.8%* | **+17.8%** |
| **Business Impact** | Catches 45% of churners | Catches 63% of churners | **+18% more customers saved** |

*Results may vary based on random seed and hyperparameter search outcomes

### Key Business Insights

1. **Contract Type is Critical:** Month-to-month customers are 3x more likely to churn
2. **Tenure Matters:** The first 6 months are the highest-risk period
3. **Service Bundle Effect:** Customers with more services show lower churn rates
4. **Payment Method Risk:** Electronic check payments correlate with higher churn

## 🔧 Technical Highlights

### Model Architecture
- **Algorithm:** Hyperparameter-tuned Random Forest
- **Feature Engineering:** 19 original features + engineered interaction features
- **Pipeline:** Integrated preprocessing and modeling pipeline
- **Validation:** Stratified train-test split + cross-validation

### Key Technical Decisions
- **Metric Choice:** Optimized for recall over accuracy (business alignment)
- **Hyperparameter Tuning:** RandomizedSearchCV for efficiency
- **Class Imbalance:** Balanced class weights + recall optimization
- **Feature Importance:** Model interpretability for business insights

### Code Quality
- **Modular Design:** Sklearn pipelines for reproducibility
- **Documentation:** Comprehensive markdown explanations
- **Best Practices:** Cross-validation, stratified sampling, random seeds

## 📚 What This Project Demonstrates

### Machine Learning Skills
- ✅ End-to-end ML workflow (EDA → Baseline → Optimization → Evaluation)
- ✅ Systematic hyperparameter tuning with proper validation
- ✅ Business-aligned metric selection and evaluation
- ✅ Model interpretability and feature importance analysis
- ✅ Production-ready model serialization

### Business Acumen
- ✅ Translation of business problems into ML objectives
- ✅ Cost-benefit analysis of different error types
- ✅ Actionable insights from model interpretation
- ✅ Clear communication of technical results to business stakeholders

### Software Engineering
- ✅ Clean, documented, reproducible code
- ✅ Proper project structure and version control
- ✅ Virtual environment and dependency management
- ✅ Jupyter notebook best practices

## 🎯 Business Applications

### Immediate Use Cases
- **Customer Retention Campaigns:** Target high-risk customers identified by the model
- **Resource Allocation:** Focus retention efforts on month-to-month contract customers
- **Early Warning System:** Monitor new customers (0-6 months tenure) closely
- **Pricing Strategy:** Consider contract incentives for high-risk segments

### ROI Potential
- **Customer Lifetime Value:** Retain customers worth $1,000+ in lifetime revenue
- **Campaign Efficiency:** 63% of targeted customers are actual churners (vs random targeting)
- **Cost Savings:** Reduce customer acquisition costs by improving retention

## 🔮 Future Enhancements

### Technical Improvements
- [ ] **Advanced Feature Engineering:** Time-series features, customer behavior patterns
- [ ] **Model Ensemble:** Combine multiple algorithms for better performance
- [ ] **Deep Learning:** Neural networks for complex pattern recognition
- [ ] **Real-time Scoring:** API endpoint for live predictions

### Business Extensions
- [ ] **Customer Segmentation:** Cluster analysis for targeted strategies
- [ ] **Retention Strategy Optimization:** A/B testing different interventions
- [ ] **Lifetime Value Prediction:** Prioritize high-value customer retention
- [ ] **Competitive Analysis:** External data integration

## 🛠️ Dependencies

```python
pandas>=1.3.0
numpy>=1.21.0
scikit-learn>=1.0.0
matplotlib>=3.4.0
seaborn>=0.11.0
jupyter>=1.0.0
scipy>=1.7.0
```


## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📞 Contact

**Sahar** - AI/ML Student  
📧 Email: [saharmoqtaderi@gmail.com]  
💼 LinkedIn: [https://www.linkedin.com/in/sahar-moghtaderi/]  
🐙 GitHub: [https://www.github.com/Sahar-Mgh]

---

## 🏆 Project Highlights

> **"This project demonstrates systematic machine learning improvement, showing how to transform a baseline model with 45% recall into an optimized solution with 63% recall through strategic hyperparameter tuning - directly translating to 18% more customers saved from churn."**

**Perfect for:** Portfolio projects, job interviews, demonstrating ML engineering skills, business-focused machine learning applications.

---

*Built with ❤️ for learning and professional development*