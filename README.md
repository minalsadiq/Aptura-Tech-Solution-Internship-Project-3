<div align="center">

# 🚀 Predictive Analytics for Customer Churn

### Aptura Tech Solutions - Data Science Internship (Batch 02) | Week 03 Project

An end-to-end **Machine Learning** project that predicts **customer churn** using the **IBM Telco Customer Churn Dataset**. The project follows an industry-standard data science workflow, covering data preprocessing, exploratory data analysis, feature engineering, model development, hyperparameter tuning, evaluation, business insights, and deployment with **Streamlit**.

<p>

<a href="https://aptura-tech-solution-internship-project-3-g9wwnpmfdwzawlkcdutm.streamlit.app/">
<img src="https://img.shields.io/badge/🚀_Live_Demo-Streamlit-red?style=for-the-badge">
</a>

<a href="https://github.com/minalsadiq/Aptura-Tech-Solution-Internship-Project-3">
<img src="https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github">
</a>

</p>

<img src="https://img.shields.io/badge/Python-3.13-blue?style=flat-square&logo=python">
<img src="https://img.shields.io/badge/Scikit--Learn-Machine_Learning-orange?style=flat-square&logo=scikitlearn">
<img src="https://img.shields.io/badge/XGBoost-Gradient_Boosting-green?style=flat-square">
<img src="https://img.shields.io/badge/Streamlit-Deployed-red?style=flat-square&logo=streamlit">
<img src="https://img.shields.io/badge/Status-Completed-success?style=flat-square">

</div>

---

# 📑 Table of Contents

- [📌 Project Overview](#-project-overview)
- [🌐 Quick Access](#-quick-access)
- [📂 Repository Structure](#-repository-structure)
- [🎯 Business Problem](#-business-problem)
- [📊 Dataset Information](#-dataset-information)
- [⚙️ Machine Learning Workflow](#️-machine-learning-workflow)

---

# 📌 Project Overview

Customer churn is one of the biggest challenges in the telecommunications industry. Losing existing customers directly impacts revenue, making customer retention a top business priority.

This project builds a **predictive machine learning model** capable of identifying customers who are likely to leave a telecom company, enabling businesses to take proactive retention actions.

### Project Highlights

- ✅ End-to-End Machine Learning Pipeline
- ✅ Data Cleaning & Preprocessing
- ✅ Exploratory Data Analysis (EDA)
- ✅ Feature Engineering
- ✅ Multiple Model Comparison
- ✅ Hyperparameter Tuning
- ✅ Model Evaluation
- ✅ Business Insights
- ✅ Interactive Streamlit Dashboard
- ✅ Production-Ready Project Structure

---

# 🌐 Quick Access

| Resource | Link |
|-----------|------|
| 🚀 Live Streamlit App | https://aptura-tech-solution-internship-project-3-g9wwnpmfdwzawlkcdutm.streamlit.app/ |
| 💻 GitHub Repository | https://github.com/minalsadiq/Aptura-Tech-Solution-Internship-Project-3 |
| 📓 Jupyter Notebook | [`notebooks/Telco_Churn_Predictive_Analytics.ipynb`](notebooks/Telco_Churn_Predictive_Analytics.ipynb) |
| 📂 Dataset | [`data/`](data/) |
| 🧠 Source Code | [`src/`](src/) |
| 🖥️ Dashboard | [`dashboard/`](dashboard/) |
| 🤖 Models | [`models/`](models/) |
| 📊 Outputs | [`outputs/`](outputs/) |
| 📑 Reports | [`reports/`](reports/) |
| 🎞️ Presentation | [`presentation/`](presentation/) |

---

# 📂 Repository Structure

```text
Aptura-Tech-Solution-Internship-Project-3
│
├── 📂 dashboard/          # Streamlit application
├── 📂 data/               # Raw & processed datasets
├── 📂 models/             # Saved trained models
├── 📂 notebooks/          # Jupyter Notebook
├── 📂 outputs/            # Predictions & evaluation results
├── 📂 presentation/       # Final presentation
├── 📂 reports/            # Technical report
├── 📂 src/                # Modular source code
├── requirements.txt
└── README.md
```

### Project Resources

| Folder | Description |
|----------|-------------|
| 📂 [`dashboard/`](dashboard/) | Interactive Streamlit application |
| 📂 [`data/`](data/) | Raw and processed datasets |
| 📂 [`models/`](models/) | Trained machine learning models |
| 📂 [`notebooks/`](notebooks/) | Complete project notebook |
| 📂 [`outputs/`](outputs/) | Metrics, predictions and figures |
| 📂 [`presentation/`](presentation/) | PowerPoint presentation |
| 📂 [`reports/`](reports/) | Final technical report |
| 📂 [`src/`](src/) | Modular Python source code |

---

# 🎯 Business Problem

Acquiring a new customer costs significantly more than retaining an existing one. Predicting customer churn enables organizations to identify high-risk customers and implement targeted retention strategies before they leave.

This project develops a classification model that helps businesses:

- Identify customers at risk of churn
- Improve customer retention
- Reduce revenue loss
- Support data-driven business decisions

---

# 📊 Dataset Information

**Dataset:** IBM Telco Customer Churn Dataset

| Attribute | Details |
|-----------|---------|
| Domain | Telecommunications |
| Records | **7,043 Customers** |
| Features | Customer Demographics, Services, Billing & Contract Information |
| Target Variable | **Churn** |

### Dataset Files

- 📄 [`data/telco.csv`](data/telco.csv)
- 📄 [`data/telco_processed.csv`](data/telco_processed.csv)

### Key Features

- Customer Demographics
- Internet & Phone Services
- Contract Information
- Payment Method
- Monthly Charges
- Total Charges
- Customer Tenure
- Churn Status

---

# ⚙️ Machine Learning Workflow

The project follows a complete end-to-end data science lifecycle.

| Stage | Description |
|--------|-------------|
| 📥 Data Collection | Load and validate raw customer data |
| 🧹 Data Cleaning | Handle missing values, duplicates, data types and inconsistencies |
| 📊 Exploratory Data Analysis | Analyze distributions, relationships and business trends |
| ⚙️ Feature Engineering | Encoding, scaling and feature selection |
| 🤖 Model Development | Train multiple classification algorithms |
| 🎯 Hyperparameter Tuning | Optimize model performance using cross-validation |
| 📈 Model Evaluation | Compare models using Accuracy, Precision, Recall, F1 and ROC-AUC |
| 💼 Business Insights | Convert model findings into actionable recommendations |

---

## 📌 Workflow Summary

```text
Raw Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Feature Engineering
      │
      ▼
Model Training
      │
      ▼
Hyperparameter Tuning
      │
      ▼
Model Evaluation
      │
      ▼
Business Insights
      │
      ▼
Streamlit Deployment
```
---

# 📈 Model Performance

After training and evaluating multiple machine learning models, the **Tuned Logistic Regression** model achieved the best balance between predictive performance and generalization.

| Metric | Result |
|---------|--------|
| **Final Model** | Logistic Regression (Tuned) |
| **Test Accuracy** | **80.2%** |
| **ROC-AUC** | **0.841** |
| **Generalization Gap** | **~0.7%** |

### Models Evaluated

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- ROC Curve

---

# 🌐 Interactive Streamlit Dashboard

A fully interactive **Streamlit** application was developed to make customer churn prediction simple and accessible.

### 🚀 Live Demo

**🔗 https://aptura-tech-solution-internship-project-3-g9wwnpmfdwzawlkcdutm.streamlit.app/**

### Dashboard Features

- 📊 Executive Business Dashboard
- 🤖 Live Customer Churn Prediction
- 📈 Model Performance Comparison
- 📉 Interactive Visualizations
- 🎯 Probability-Based Predictions
- 💼 Business Insights & Recommendations

Dashboard Source Code:

📂 [`dashboard/`](dashboard/)

---

# 📝 Internship Questions

## Question 1 - Overfitting Analysis

A practical demonstration of overfitting using an unconstrained **Decision Tree**.

Topics covered:

- Bias-Variance Tradeoff
- Causes of Overfitting
- Generalization
- Cross-Validation
- Regularization Techniques
- Ensemble Learning

---

## Question 2 - Scaling to 50 Million Records

A production-ready architecture was proposed for handling large-scale datasets.

Topics include:

- Apache Spark
- Dask
- Distributed Processing
- Feature Store
- Lakehouse Architecture
- Cloud Deployment
- Bayesian Hyperparameter Optimization
- Cost Optimization

---

# 💻 Technologies Used

| Category | Tools |
|----------|-------|
| **Programming** | Python |
| **Data Processing** | Pandas, NumPy |
| **Machine Learning** | Scikit-learn, XGBoost |
| **Visualization** | Matplotlib, Seaborn, Plotly |
| **Deployment** | Streamlit |
| **Development** | Jupyter Notebook, VS Code |

---

# 🚀 Getting Started

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/minalsadiq/Aptura-Tech-Solution-Internship-Project-3.git

cd Aptura-Tech-Solution-Internship-Project-3
```

---

## 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

Requirements:

📄 [`requirements.txt`](requirements.txt)

---

## 3️⃣ Run the Machine Learning Pipeline

```bash
cd src

python run_pipeline.py
```

Source Code:

📂 [`src/`](src/)

---

## 4️⃣ Launch Streamlit Dashboard

```bash
cd dashboard

streamlit run app.py
```

---

## 5️⃣ Open the Notebook

```bash
jupyter notebook notebooks/Telco_Churn_Predictive_Analytics.ipynb
```

Notebook:

📓 [`notebooks/Telco_Churn_Predictive_Analytics.ipynb`](notebooks/Telco_Churn_Predictive_Analytics.ipynb)

---

# 📂 Project Deliverables

| Deliverable | Link |
|-------------|------|
| 📓 Executed Notebook | [`notebooks/`](notebooks/) |
| 🧠 Source Code | [`src/`](src/) |
| 🤖 Trained Models | [`models/`](models/) |
| 📊 Outputs | [`outputs/`](outputs/) |
| 📑 Technical Report | [`reports/`](reports/) |
| 🎞️ Presentation | [`presentation/`](presentation/) |
| 🖥️ Streamlit Dashboard | [`dashboard/`](dashboard/) |

---

# 📚 Learning Outcomes

This project demonstrates practical experience in:

- End-to-End Machine Learning
- Predictive Analytics
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Classification Algorithms
- Hyperparameter Optimization
- Model Evaluation
- Business Intelligence
- Streamlit Deployment
- Production-Ready Project Development

---

# 🔮 Future Improvements

Potential enhancements include:

- Docker Containerization
- CI/CD Pipeline
- MLflow Experiment Tracking
- Automated Model Retraining
- FastAPI Integration
- Cloud Deployment (AWS, Azure, GCP)
- Model Monitoring
- Data Drift Detection
- Explainable AI (SHAP/LIME)
- MLOps Integration

---

# 👩‍💻 Author

## **Minal Sadiq**

**Aspiring Data Scientist | AI Engineer**

Passionate about building production-ready Machine Learning solutions, transforming raw data into actionable business insights, and developing scalable AI applications using modern Data Science and MLOps practices.

- 💼 **GitHub:** https://github.com/minalsadiq
- 🚀 **Project Repository:** https://github.com/minalsadiq/Aptura-Tech-Solution-Internship-Project-3
- 🌐 **Live Demo:** https://aptura-tech-solution-internship-project-3-g9wwnpmfdwzawlkcdutm.streamlit.app/

---

# Acknowledgements

Special thanks to:

- IBM Telco Customer Churn Dataset
- Aptura Tech Solutions – Data Science Internship Program
- Scikit-learn
- XGBoost
- Streamlit
- Open Source Python Community

---

<div align="center">

### ⭐ If you found this project useful, consider giving it a star!

**Thank you for visiting this repository. Feedback and contributions are always welcome.**

</div>
