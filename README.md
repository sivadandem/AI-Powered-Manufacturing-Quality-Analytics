# 🚗 AI-Powered Product Quality Intelligence Dashboard

## Manufacturing Quality Analytics using Artificial Intelligence, Natural Language Processing, SQL, Machine Learning & Power BI

![Python](https://img.shields.io/badge/Python-3.11-blue)
![SQL](https://img.shields.io/badge/SQLite-orange)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-XGBoost-success)
![NLP](https://img.shields.io/badge/NLP-NLTK-green)
![Power BI](https://img.shields.io/badge/Visualization-Power%20BI-yellow)
![License](https://img.shields.io/badge/License-MIT-red)

---

# 📌 Project Overview

Manufacturing organizations receive thousands of customer complaints every year describing product failures, safety incidents, recalls, and reliability issues.

These complaints contain valuable information that can help engineers improve product quality, identify recurring failures, reduce warranty costs, and enhance customer safety.

Traditional reporting methods often rely on structured data such as complaint counts or manufacturer statistics. However, a significant portion of engineering knowledge exists within customer-written complaint narratives, making manual analysis difficult and time-consuming.

This project demonstrates how **Artificial Intelligence, Natural Language Processing (NLP), SQL, Machine Learning, and Business Intelligence** can be integrated into a unified analytics framework to transform raw customer complaints into actionable manufacturing intelligence.

Using the **National Highway Traffic Safety Administration (NHTSA)** Vehicle Complaint Dataset, the project develops an end-to-end analytics pipeline that includes:

- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis
- SQL Business Analytics
- AI-Assisted Complaint Intelligence
- Natural Language Processing
- Machine Learning
- Power BI Dashboard

The final solution enables manufacturing organizations to identify recurring quality issues, predict complaint severity, support engineering investigations, and improve decision-making through interactive dashboards.

---

# 🎯 Business Problem

Vehicle manufacturers receive a high volume of customer complaints covering:

- Engine failures
- Brake defects
- Steering problems
- Electrical failures
- Airbag issues
- Fire incidents
- Crash reports
- Injury reports
- Product recalls

Manual analysis of these complaints is challenging because:

- Complaint volumes are extremely large.
- Customer narratives are unstructured.
- Root causes are difficult to identify manually.
- Engineering investigations require significant effort.
- Important safety issues may remain hidden.

This project demonstrates how modern analytics can automate much of this process by combining structured analytics with Artificial Intelligence.

---

# 🎯 Project Objectives

The project aims to:

- Clean and preprocess large manufacturing datasets.
- Identify recurring manufacturing quality issues.
- Analyze customer complaint trends.
- Perform SQL-based business intelligence.
- Apply AI to summarize customer complaints.
- Extract hidden patterns using NLP.
- Predict complaint severity using Machine Learning.
- Develop interactive Power BI dashboards.
- Support engineering decision-making.

---

# 📂 Dataset

## Source

**National Highway Traffic Safety Administration (NHTSA)**

Vehicle Owner Complaint Database

https://www.nhtsa.gov/

---

## Dataset Summary

| Attribute | Description |
|-----------|-------------|
| Dataset | NHTSA Vehicle Complaint Database |
| Domain | Manufacturing Quality Analytics |
| Records | ~271,688 |
| Format | CSV |
| Complaint Type | Structured + Unstructured |
| Industry | Automotive Manufacturing |

---

## Dataset Variables

The dataset contains:

- Manufacturer
- Make
- Model
- Model Year
- Vehicle Components
- Complaint Summary
- Crash Information
- Fire Information
- Injury Information
- Fatality Information
- Incident Date
- Complaint Date

---

# 🛠 Technologies Used

## Programming

- Python

## Data Analysis

- Pandas
- NumPy

## Database

- SQLite
- SQL

## Visualization

- Matplotlib
- Power BI

## Artificial Intelligence

- OpenAI GPT
- Prompt Engineering

## Natural Language Processing

- NLTK
- Tokenization
- Stopword Removal
- Lemmatization
- TF-IDF
- Topic Modeling (LDA)

## Machine Learning

- Scikit-Learn
- Logistic Regression
- Random Forest
- XGBoost

## Development Environment

- Jupyter Notebook

---

# 📊 Complete Project Workflow

```text
Business Understanding
        │
        ▼
Data Understanding
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Exploratory Data Analysis
        │
        ▼
SQL Business Analytics
        │
        ▼
AI-Assisted Complaint Intelligence
        │
        ▼
Natural Language Processing
        │
        ▼
Machine Learning
        │
        ▼
Power BI Dashboard
        │
        ▼
Business Recommendations
```

---

# 📈 Project Phases

## Phase 1 — Business Understanding

This phase defines the manufacturing quality problem and establishes the objectives of the project.

Activities performed:

- Problem Definition
- Business Objectives
- Success Criteria
- Manufacturing Context
- Analytics Roadmap

---

## Phase 2 — Data Understanding

The raw NHTSA complaint dataset was explored to understand its characteristics.

Activities performed:

- Dataset Exploration
- Variable Inspection
- Missing Value Analysis
- Data Type Validation
- Descriptive Statistics
- Data Quality Assessment

---

## Phase 3 — Data Cleaning & Feature Engineering

The raw complaint data required extensive preprocessing before analysis.

Cleaning operations included:

- Missing value handling
- Duplicate removal
- Date conversion
- Text standardization
- Data validation

New analytical features were created:

- Incident Year
- Incident Month
- Complaint Year
- Reporting Delay Days
- Severity Category

These engineered variables enabled trend analysis and Machine Learning.

---

## Phase 4 — Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to understand complaint behaviour.

Analyses included:

- Complaint Distribution
- Manufacturer Analysis
- Component Analysis
- Crash Analysis
- Fire Analysis
- Injury Analysis
- Fatality Analysis
- Reporting Delay Analysis
- Complaint Severity Distribution
- Correlation Analysis

### Key Findings

- Engine complaints dominated the dataset.
- Complaint volumes increased over time.
- Steering and braking systems were frequently reported.
- Most complaints were routine complaints.
- Safety incidents remained comparatively rare.

---

## Phase 5 — Advanced Statistical Analysis

Additional statistical analyses were performed to support manufacturing quality investigations.

Activities included:

- Distribution Analysis
- Trend Analysis
- Summary Statistics
- Relationship Analysis
- Engineering Interpretation

These analyses provided additional context for the SQL, AI, NLP, and Machine Learning phases.

---

## Phase 6 — SQL Business Analytics

The cleaned dataset was imported into a SQLite database.

SQL queries answered several real-world manufacturing questions.

Examples included:

- Top manufacturers by complaint volume
- Most affected vehicle components
- Crash rate by manufacturer
- Reporting delay by manufacturer
- Complaint trends over time
- Most affected vehicle models
- Complaint severity distribution
- Manufacturer rankings

Business benefits:

- Operational reporting
- Quality monitoring
- Engineering investigation support
- Decision-making

---

## Phase 7 — AI-Assisted Complaint Intelligence

Generative Artificial Intelligence was used to analyse customer complaint narratives.

A structured engineering prompt was developed to automatically generate:

- Complaint Summary
- Root Cause Hypothesis
- Affected Component
- Severity Assessment
- Engineering Recommendation
- Customer Impact

The AI consistently identified recurring issues involving:

- Engine failures
- Cooling systems
- Oil systems
- Loss of power
- Warning lights
- Overheating

AI-assisted analysis significantly reduced manual complaint review while providing structured engineering insights.

---

## Phase 8 — Natural Language Processing (NLP)

Natural Language Processing was applied to more than 270,000 complaint narratives.

The NLP pipeline included:

### Text Preprocessing

- Lowercasing
- Punctuation Removal
- Number Removal
- Text Cleaning

### Tokenization

Complaint narratives were converted into individual words.

### Stopword Removal

Standard English stopwords and domain-specific stopwords were removed while preserving important negation words such as:

- not
- no
- nor

### Lemmatization

Words were reduced to their base forms to improve consistency.

### Word Frequency Analysis

Frequently occurring engineering terms included:

- engine
- failure
- warning
- brake
- steering
- recall
- repair

### Bigram Analysis

Frequently occurring word pairs included:

- warning light
- check engine
- steering wheel
- recall repair
- engine light

### TF-IDF

TF-IDF identified the most informative complaint terms within the dataset.

### Topic Modeling (LDA)

Five latent topics were discovered, representing:

- Engine Failures
- Braking & Steering
- Vehicle Body Components
- Engine Lubrication
- Electrical & Battery Systems

The NLP findings strongly supported the results obtained through Exploratory Data Analysis, SQL Business Analytics, and AI-Assisted Complaint Intelligence.


---

# 🤖 Phase 9 — Machine Learning

Machine Learning was used to automatically classify complaint severity based on the structured complaint information.

The objective was to determine whether complaint severity could be predicted accurately using supervised learning algorithms.

---

## Problem Statement

The engineered **Severity Category** served as the target variable.

Five complaint classes were used:

- Complaint
- Crash
- Injury
- Fire
- Fatal

This is a **multi-class classification** problem.

---

## Feature Selection

The following variables were used as input features:

- Manufacturer
- Make
- Model
- Model Year
- Components
- Incident Year
- Incident Month
- Complaint Year
- Reporting Delay Days

Target Variable:

```text
Severity Category
```

---

## Data Preprocessing

Before model training, several preprocessing steps were performed.

### Label Encoding

The target variable was encoded into numerical labels using **LabelEncoder**.

---

### One-Hot Encoding

Categorical variables such as:

- Manufacturer
- Make
- Model
- Components

were transformed using **One-Hot Encoding**.

---

### Train-Test Split

The dataset was divided into:

- Training Set (80%)
- Testing Set (20%)

This ensured that model performance was evaluated on previously unseen complaint records.

---

# Models Developed

Three supervised Machine Learning algorithms were implemented.

## 1. Logistic Regression

Logistic Regression served as the baseline classification model.

### Performance

| Metric | Score |
|----------|---------|
| Accuracy | **93.90%** |
| Precision | **92.20%** |
| Recall | **93.90%** |
| F1 Score | **91.73%** |

---

## 2. Random Forest

Random Forest improved prediction performance by combining multiple decision trees.

### Performance

| Metric | Score |
|----------|---------|
| Accuracy | **95.17%** |
| Precision | **94.59%** |
| Recall | **95.17%** |
| F1 Score | **93.64%** |

Random Forest significantly improved prediction for Crash, Fire, and Injury complaints.

---

## 3. XGBoost

Extreme Gradient Boosting (XGBoost) achieved the strongest predictive performance.

### Performance

| Metric | Score |
|----------|---------|
| Accuracy | **96.13%** |
| Precision | **95.42%** |
| Recall | **96.13%** |
| F1 Score | **95.49%** |

XGBoost consistently outperformed the remaining algorithms across all evaluation metrics.

---

# Model Comparison

| Model | Accuracy | Precision | Recall | F1 Score |
|---------|----------|-----------|--------|----------|
| Logistic Regression | 93.90% | 92.20% | 93.90% | 91.73% |
| Random Forest | 95.17% | 94.59% | 95.17% | 93.64% |
| **XGBoost** | **96.13%** | **95.42%** | **96.13%** | **95.49%** |

---

# Final Selected Model

🏆 **XGBoost**

Reasons:

- Highest Accuracy
- Highest Precision
- Highest Recall
- Highest F1 Score
- Excellent performance on structured manufacturing data
- Strong generalization capability

Although prediction of the **Fatal** class remained difficult because of severe class imbalance, XGBoost demonstrated the strongest overall performance and was selected as the final predictive model.

---

# 📊 Phase 10 — Power BI Dashboard

To support executive decision-making, an interactive Power BI dashboard was developed.

The dashboard transforms analytical findings into intuitive visualizations for manufacturing quality engineers and business stakeholders.

## Dashboard Pages

### Executive Dashboard

Provides an overview of manufacturing quality performance.

KPIs include:

- Total Complaints
- Total Manufacturers
- Total Vehicle Models
- Total Components
- Average Reporting Delay
- Total Crashes
- Total Fires
- Total Injuries
- Total Fatalities

---

### Manufacturer Analysis

Provides manufacturer-level quality insights.

Visualizations include:

- Complaint Count by Manufacturer
- Top Vehicle Models
- Complaint Trend
- Severity Distribution
- Reporting Delay
- Manufacturer Comparison

---

### Component Analysis

Focuses on component-level quality issues.

Visualizations include:

- Most Affected Components
- Component Trend
- Component Severity
- Component Distribution

---

### AI & NLP Dashboard

Summarizes findings obtained from Artificial Intelligence and Natural Language Processing.

Includes:

- AI Engineering Summary
- Most Frequent Words
- Bigram Analysis
- Topic Modeling
- TF-IDF Keywords
- Word Cloud

---

### Machine Learning Dashboard

Displays predictive analytics results.

Includes:

- Model Comparison
- Accuracy Comparison
- Precision Comparison
- Recall Comparison
- F1 Comparison
- Confusion Matrices

---

# 📈 Key Business Insights

The project generated several important manufacturing quality insights.

- Complaint volume has increased steadily over time.
- Engine systems generate the largest number of customer complaints.
- Steering, braking, powertrain, and electrical systems remain major quality concerns.
- Warning lights frequently accompany reported failures.
- Customer complaint narratives contain valuable engineering information.
- Artificial Intelligence significantly reduces manual complaint review effort.
- Natural Language Processing identifies hidden complaint themes.
- Machine Learning can accurately predict complaint severity.
- XGBoost achieved the strongest predictive performance.

---

# 💼 Business Value

The developed analytical framework enables manufacturing organizations to:

- Detect recurring quality issues earlier.
- Prioritize engineering investigations.
- Reduce manual complaint review.
- Improve product reliability.
- Improve customer safety.
- Support recall planning.
- Enhance supplier quality management.
- Enable data-driven quality monitoring.

---

# ⚠ Project Limitations

Although the project achieved excellent results, several limitations remain.

- Complaint data is observational and does not establish causality.
- Fatal complaints represent a very small proportion of the dataset.
- Machine Learning performance is affected by class imbalance.
- AI-generated engineering recommendations require expert validation.
- NLP identifies statistical language patterns rather than confirmed engineering failures.

---

# 🚀 Future Work

Potential future enhancements include:

- Hyperparameter Optimization
- SMOTE for Class Balancing
- Deep Learning Models
- Transformer-based NLP (BERT)
- Real-Time Complaint Monitoring
- Predictive Maintenance
- Power BI Service Deployment
- Automated Recall Detection
- Integration with Warranty Claims
- Integration with IoT Vehicle Sensor Data

---

# 📁 Repository Structure

```text
AI-Powered-Product-Quality-Intelligence-Dashboard/
│
├── README.md
├── PROJECT_REPORT.md
│
├── data/
│   ├── cleaned_vehicle_complaints.csv
│   ├── cleaned_nhtsa_complaints.csv
│   └── llm_sample.csv
│
├── database/
│   └── manufacturing_quality.db
│
├── notebooks/
│   ├── 06_SQL_Business_Analytics.ipynb
│   ├── 07_AI_Assisted_Complaint_Intelligence.ipynb
│   ├── 08_Natural_Language_Processing.ipynb
│   ├── 09_Machine_Learning.ipynb
│   └── 10_Conclusion_and_Future_Work.ipynb
│
├── dashboard/
│   └── Manufacturing_Quality_Dashboard.pbix
│
└── NHTSA_DATASET/
```

---

# ⚙ Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/AI-Powered-Product-Quality-Intelligence-Dashboard.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebooks in numerical order to reproduce the complete analysis.

---

# 📦 Requirements

Core Python libraries used in this project include:

```text
pandas
numpy
matplotlib
scikit-learn
xgboost
nltk
wordcloud
jupyter
sqlite3
```

---

# 🎓 Skills Demonstrated

This project demonstrates practical experience in:

### Data Analytics

- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis
- Statistical Analysis

### Database

- SQL
- SQLite

### Artificial Intelligence

- Prompt Engineering
- OpenAI GPT
- AI-Assisted Complaint Analysis

### Natural Language Processing

- Text Cleaning
- Tokenization
- Stopword Removal
- Lemmatization
- Word Frequency Analysis
- Bigram Analysis
- TF-IDF
- Topic Modeling (LDA)

### Machine Learning

- Logistic Regression
- Random Forest
- XGBoost
- Model Evaluation
- Classification Reports
- Confusion Matrix Analysis

### Business Intelligence

- Power BI
- KPI Development
- Dashboard Design

### Manufacturing Analytics

- Manufacturing Quality Analysis
- Complaint Intelligence
- Root Cause Analysis
- Predictive Quality Analytics

---

# 📚 References

## Dataset

National Highway Traffic Safety Administration (NHTSA)

Vehicle Owner Complaint Database

https://www.nhtsa.gov/

---

## Documentation

- Pandas Documentation
- NumPy Documentation
- Scikit-Learn Documentation
- XGBoost Documentation
- NLTK Documentation
- SQLite Documentation
- Microsoft Power BI Documentation
- OpenAI API Documentation

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Jashwanth Reddy Yerragunta**

Master's in Data Analytics

Technological University of the Shannon (TUS), Ireland

---

# ⭐ Conclusion

This project presents a complete end-to-end **Manufacturing Quality Analytics** solution integrating **Python, SQL, Artificial Intelligence, Natural Language Processing, Machine Learning, and Power BI**.

Using more than **271,000 real-world customer vehicle complaints** from the NHTSA, the project transformed raw structured and unstructured data into actionable business intelligence.

The combination of SQL for business analytics, AI for complaint interpretation, NLP for text mining, and Machine Learning for severity prediction demonstrates how modern analytics techniques can support manufacturing quality management, engineering investigations, and executive decision-making.

Among the evaluated models, **XGBoost** achieved the highest predictive performance with:

- **Accuracy:** 96.13%
- **Precision:** 95.42%
- **Recall:** 96.13%
- **F1 Score:** 95.49%

This project showcases an end-to-end analytics workflow and demonstrates practical skills in data engineering, business intelligence, artificial intelligence, and predictive analytics applicable to modern manufacturing environments.
