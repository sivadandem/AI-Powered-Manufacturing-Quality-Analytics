# AI-Powered Manufacturing Quality Analytics
## An End-to-End Data Analytics Project Using SQL, Artificial Intelligence, Natural Language Processing, Machine Learning, and Power BI

---

## Project Information

**Project Title**

AI-Powered Manufacturing Quality Analytics: Customer Complaint Analysis Using SQL, Artificial Intelligence, Natural Language Processing, Machine Learning, and Business Intelligence

**Domain**

Manufacturing Quality Analytics

**Dataset**

National Highway Traffic Safety Administration (NHTSA) Vehicle Complaint Dataset

**Project Type**

End-to-End Data Analytics Project

**Technologies Used**

- Python
- Pandas
- NumPy
- SQLite
- SQL
- Matplotlib
- NLTK
- Scikit-Learn
- XGBoost
- OpenAI GPT
- Jupyter Notebook
- Power BI

---

# Executive Summary

Modern manufacturing organizations receive thousands of customer complaints every year describing product failures, safety concerns, and reliability issues. While traditional analytical techniques such as SQL and statistical analysis are effective for structured data, they are limited in their ability to interpret unstructured customer narratives. This project demonstrates how Artificial Intelligence, Natural Language Processing, Machine Learning, SQL, and Business Intelligence can be integrated into a unified analytics pipeline to transform raw customer complaints into actionable manufacturing insights.

Using approximately **271,000+ vehicle complaint records** from the National Highway Traffic Safety Administration (NHTSA), this project develops a complete analytical workflow beginning with data understanding and preprocessing, followed by exploratory data analysis, SQL-based business intelligence, AI-assisted complaint interpretation, Natural Language Processing, predictive machine learning, and interactive Power BI dashboards.

Exploratory Data Analysis identified recurring complaint patterns involving engine systems, powertrains, steering, braking, and electrical components. SQL was used to answer key business questions related to complaint trends, manufacturer performance, reporting delays, and component reliability.

Large Language Models (LLMs) were introduced to analyze unstructured complaint narratives by generating summaries, identifying potential root causes, assessing severity, and recommending engineering actions. Natural Language Processing techniques including tokenization, stopword removal, lemmatization, word frequency analysis, TF-IDF, bigram analysis, and topic modeling were then applied to uncover hidden textual patterns.

Finally, three supervised Machine Learning models—Logistic Regression, Random Forest, and XGBoost—were developed to predict complaint severity. XGBoost achieved the highest overall performance with an accuracy of **96.13%**, demonstrating the effectiveness of ensemble learning for manufacturing quality prediction.

The project concludes with an interactive Power BI dashboard that enables manufacturing managers and quality engineers to monitor complaint trends, manufacturer performance, component failures, AI-generated insights, and predictive analytics through an executive-friendly interface.

Overall, this project illustrates how modern data analytics can support manufacturing organizations in improving product quality, accelerating engineering investigations, reducing manual analysis effort, and enhancing customer safety.

---

# Table of Contents

1. Introduction
2. Business Understanding
3. Dataset Description
4. Data Understanding
5. Data Cleaning and Feature Engineering
6. Exploratory Data Analysis
7. SQL Business Analytics
8. AI-Assisted Complaint Intelligence
9. Natural Language Processing
10. Machine Learning
11. Power BI Dashboard
12. Results and Discussion
13. Business Recommendations
14. Project Limitations
15. Future Work
16. Conclusion
17. Repository Structure
18. Installation Guide
19. References

---

# Chapter 1 — Introduction

## 1.1 Background

Manufacturing organizations continuously strive to improve product quality, reduce warranty costs, enhance customer satisfaction, and maintain compliance with safety regulations. One of the most valuable sources of information for identifying quality issues is customer complaint data.

Vehicle owners frequently report defects related to engine performance, braking systems, steering mechanisms, electrical systems, airbags, and other vehicle components. These complaints often contain detailed descriptions of failures, environmental conditions, repair histories, and safety concerns. When analyzed effectively, customer complaints provide valuable insights into recurring defects and emerging quality issues.

However, modern complaint databases contain hundreds of thousands of records, making manual analysis impractical. Traditional analytical techniques are effective for structured numerical data but struggle to interpret free-text complaint narratives.

Recent advances in Artificial Intelligence, Natural Language Processing, and Machine Learning provide new opportunities to automate complaint analysis and support engineering decision-making. By integrating these technologies with SQL and Business Intelligence tools, organizations can develop comprehensive quality monitoring systems capable of transforming raw complaint data into actionable business intelligence.

This project demonstrates the application of an end-to-end analytics pipeline for manufacturing quality analysis using real-world customer complaint data obtained from the National Highway Traffic Safety Administration (NHTSA).

---

## 1.2 Problem Statement

Manufacturing companies receive a large volume of customer complaints describing product failures and safety incidents. Although structured information such as manufacturer names, model years, and component categories can be analyzed using traditional database queries, the unstructured complaint narratives often contain the most valuable engineering information.

Manual review of thousands of complaint narratives is time-consuming, inconsistent, and difficult to scale. Furthermore, identifying recurring patterns across multiple manufacturers and vehicle components requires significant analytical effort.

The challenge addressed in this project is to develop a comprehensive analytical framework capable of transforming structured and unstructured complaint data into meaningful business intelligence. The framework should support descriptive analytics, predictive analytics, and AI-assisted engineering insights while remaining accessible to manufacturing decision-makers through interactive dashboards.

---

## 1.3 Aim

The primary aim of this project is to develop an AI-powered manufacturing quality analytics framework that integrates SQL, Artificial Intelligence, Natural Language Processing, Machine Learning, and Business Intelligence to analyze customer complaint data and generate actionable manufacturing insights.

---

## 1.4 Objectives

The objectives of this project are to:

- Collect and analyze real-world vehicle complaint data.
- Clean and preprocess structured and unstructured complaint records.
- Engineer additional analytical features.
- Perform Exploratory Data Analysis to identify complaint trends.
- Answer business questions using SQL.
- Apply Artificial Intelligence to summarize customer complaints and generate engineering recommendations.
- Perform Natural Language Processing to discover recurring textual patterns.
- Develop Machine Learning models to predict complaint severity.
- Compare multiple predictive algorithms.
- Design an interactive Power BI dashboard for executive decision-making.
- Demonstrate the integration of modern analytics technologies within manufacturing quality management.

---

## 1.5 Scope

This project focuses on customer complaints submitted to the National Highway Traffic Safety Administration (NHTSA). The analysis includes structured complaint information such as manufacturers, vehicle models, component categories, crash indicators, and injury statistics, as well as unstructured customer-written complaint narratives.

The project covers the complete analytics lifecycle from data acquisition and preprocessing to predictive modeling and dashboard visualization. While the generated insights support manufacturing quality investigations, they are intended as decision-support tools rather than direct engineering diagnoses.

---

## 1.6 Technologies Used

The project combines multiple technologies to create an end-to-end analytics solution.

| Category | Technologies |
|----------|--------------|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Database | SQLite, SQL |
| Data Visualization | Matplotlib, Power BI |
| Artificial Intelligence | OpenAI GPT |
| Natural Language Processing | NLTK |
| Machine Learning | Scikit-Learn, XGBoost |
| Development Environment | Jupyter Notebook |

---

## 1.7 Project Workflow

The project follows a structured analytics pipeline.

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
Results & Recommendations
```

---

## 1.8 Expected Outcomes

By the end of this project, the following outcomes are achieved:

- A fully cleaned and engineered manufacturing complaint dataset.
- Comprehensive exploratory analysis of customer complaint trends.
- SQL-based business intelligence addressing key manufacturing questions.
- AI-generated engineering summaries and recommendations.
- NLP-driven identification of recurring complaint themes.
- Predictive Machine Learning models for complaint severity classification.
- Interactive Power BI dashboards supporting executive decision-making.
- A reusable end-to-end analytics framework applicable to manufacturing quality management.

---

## 1.9 Chapter Summary

This chapter introduced the motivation, objectives, scope, technologies, and overall workflow of the project. It established the business context for manufacturing quality analytics and highlighted the need for integrating traditional analytics with Artificial Intelligence, Natural Language Processing, Machine Learning, and Business Intelligence.

The following chapter presents the business understanding and describes the manufacturing quality challenges addressed throughout this project.


# Chapter 2 — Business Understanding

## 2.1 Introduction

Manufacturing organizations continuously monitor product quality to ensure customer satisfaction, reduce warranty costs, improve product reliability, and comply with government safety regulations. Customer complaints provide one of the earliest indicators of product defects and recurring engineering problems.

Unlike controlled laboratory testing, customer complaints represent real-world operating conditions where products are exposed to diverse environmental factors, driving behaviors, and usage patterns. Consequently, complaint databases provide valuable information for identifying manufacturing defects that may not be detected during product development.

The National Highway Traffic Safety Administration (NHTSA) maintains one of the world's largest publicly available vehicle complaint databases. Each complaint contains structured information such as manufacturer, vehicle model, component category, and incident details, along with an unstructured customer-written narrative describing the issue.

Analyzing this large volume of structured and unstructured data manually is impractical. Therefore, advanced analytics techniques including SQL, Artificial Intelligence, Natural Language Processing, and Machine Learning were employed throughout this project to transform raw complaints into actionable business intelligence.

---

## 2.2 Business Problem

Vehicle manufacturers receive thousands of customer complaints every year covering a wide range of mechanical failures, safety incidents, and reliability concerns.

These complaints often involve:

- Engine failures
- Brake malfunctions
- Steering issues
- Electrical faults
- Airbag defects
- Transmission problems
- Fuel system failures

Although manufacturers maintain structured complaint databases, much of the valuable engineering information exists within customer-written narratives that cannot easily be analyzed using traditional database queries.

Without automated analytical techniques, engineering teams face several challenges:

- Manual review is time-consuming.
- Large complaint volumes delay investigations.
- Emerging quality trends may remain undetected.
- Root cause identification requires significant engineering effort.
- Complaint prioritization becomes inconsistent.

This project addresses these challenges by developing a comprehensive analytics framework capable of automatically extracting meaningful insights from both structured and unstructured complaint data.

---

## 2.3 Business Objectives

The project was designed to support manufacturing quality management through the following objectives:

- Understand historical complaint behaviour.
- Identify recurring product quality issues.
- Monitor complaint trends over time.
- Evaluate manufacturer performance.
- Discover frequently failing vehicle components.
- Analyze customer-written complaint narratives.
- Predict complaint severity using Machine Learning.
- Generate engineering recommendations using Artificial Intelligence.
- Develop executive dashboards for decision support.

---

## 2.4 Business Questions

Several business questions guided the analytical workflow.

### General Business Questions

- Which manufacturers receive the highest number of complaints?
- Which vehicle components fail most frequently?
- Which manufacturers experience higher crash rates?
- Which vehicle models generate the largest complaint volumes?
- How have complaints changed over time?
- How long do customers delay reporting incidents?

### AI Questions

- What recurring product failures appear within complaint narratives?
- What engineering recommendations can AI generate?
- Which root causes are repeatedly suggested?

### NLP Questions

- Which engineering terms appear most frequently?
- What hidden topics exist within complaint narratives?
- Which phrases frequently occur together?

### Machine Learning Questions

- Can complaint severity be predicted automatically?
- Which Machine Learning model performs best?
- Can predictive analytics support manufacturing quality management?

---

## 2.5 Expected Business Value

The completed analytics framework provides several practical benefits.

### Manufacturing Benefits

- Faster engineering investigations.
- Reduced manual complaint review.
- Earlier identification of recurring defects.
- Improved product quality monitoring.
- Better prioritization of safety-related complaints.
- Data-driven engineering decisions.

### Customer Benefits

- Improved vehicle reliability.
- Faster recall identification.
- Increased customer safety.
- Better warranty support.

### Organizational Benefits

- Reduced warranty costs.
- Improved regulatory compliance.
- Improved product development.
- Enhanced manufacturing quality.

---

## 2.6 Chapter Summary

This chapter established the business motivation for the project and defined the manufacturing challenges addressed throughout the analysis.

The following chapter describes the dataset used during the project.

---

# Chapter 3 — Dataset Description

## 3.1 Dataset Source

The dataset used throughout this project was obtained from the National Highway Traffic Safety Administration (NHTSA).

The NHTSA Vehicle Complaint Database contains publicly available customer complaints submitted by vehicle owners regarding safety defects, product failures, and reliability issues affecting vehicles sold within the United States.

The dataset represents real-world customer experiences and therefore provides an excellent foundation for manufacturing quality analytics.

---

## 3.2 Dataset Characteristics

| Attribute | Description |
|-----------|-------------|
| Dataset Name | NHTSA Vehicle Complaint Dataset |
| Source | National Highway Traffic Safety Administration |
| Domain | Manufacturing Quality Analytics |
| Format | CSV |
| Records | Approximately 271,000+ |
| Data Type | Structured + Unstructured |

---

## 3.3 Main Variables

The dataset contains both structured and unstructured information.

### Structured Variables

- Manufacturer
- Vehicle Make
- Vehicle Model
- Model Year
- Component
- Product Category
- Crash Indicator
- Fire Indicator
- Number of Injuries
- Number of Deaths
- Incident Date
- Complaint Filing Date

### Unstructured Variable

- Complaint Summary (customer-written narrative)

The complaint summary represents the most valuable source of engineering information because it describes the customer's experience in natural language.

---

## 3.4 Dataset Quality

The original dataset required several preprocessing steps before analysis.

Common data quality issues included:

- Missing values
- Inconsistent text formatting
- Date conversion issues
- Duplicate records
- Mixed data types
- Incomplete complaint narratives

These issues were addressed during the Data Cleaning and Feature Engineering phase.

---

## 3.5 Chapter Summary

This chapter introduced the dataset used throughout the project.

The following chapter explores the data in greater detail before cleaning and preprocessing.

---

# Chapter 4 — Data Understanding

## 4.1 Introduction

Before performing any analytical techniques, it was necessary to understand the structure, quality, and characteristics of the dataset.

Data Understanding involved exploring the available variables, examining missing values, inspecting data types, and identifying potential preprocessing requirements.

---

## 4.2 Dataset Exploration

The dataset was initially explored using Python and Pandas.

Key exploratory activities included:

- Viewing dataset dimensions.
- Inspecting column names.
- Checking data types.
- Identifying missing values.
- Reviewing summary statistics.
- Examining sample records.

These exploratory steps provided an overview of the available information before data cleaning.

---

## 4.3 Missing Values

Several variables contained missing observations.

Missing values were assessed to determine whether they represented:

- Truly unavailable information.
- Optional reporting fields.
- Data collection inconsistencies.

Appropriate strategies were applied depending on the variable type.

---

## 4.4 Data Types

The dataset contained multiple variable types.

### Text Variables

- Manufacturer
- Model
- Components
- Complaint Summary

### Numerical Variables

- Number of Injuries
- Number of Deaths

### Date Variables

- Incident Date
- Complaint Filing Date

Understanding these data types was essential for selecting appropriate analytical techniques.

---

## 4.5 Initial Observations

Several important observations emerged during the initial exploration.

- Complaint narratives varied considerably in length.
- Engine-related complaints appeared frequently.
- Most complaints involved no injuries or fatalities.
- Date variables enabled time-series analysis.
- Complaint narratives contained valuable engineering information suitable for NLP and AI analysis.

---

## 4.6 Chapter Summary

Data Understanding provided the foundation for all subsequent analytical phases.

The following chapter describes the preprocessing and feature engineering techniques used to prepare the dataset.

---

# Chapter 5 — Data Cleaning and Feature Engineering

## 5.1 Introduction

Real-world manufacturing data is rarely suitable for direct analysis.

The complaint dataset required extensive preprocessing before SQL analysis, Artificial Intelligence, Natural Language Processing, and Machine Learning could be applied.

This chapter describes the techniques used to improve data quality and engineer additional analytical features.

---

## 5.2 Data Cleaning

Several preprocessing operations were performed.

### Missing Value Treatment

Missing observations were identified and handled using appropriate strategies depending on the variable.

### Duplicate Removal

Duplicate complaint records were removed to prevent analytical bias.

### Data Type Conversion

Date fields were converted into Python datetime format.

Numerical variables were converted into appropriate integer or floating-point formats.

### Text Standardization

Complaint narratives were standardized by removing unnecessary formatting inconsistencies.

---

## 5.3 Feature Engineering

Several additional analytical variables were created.

### Incident Year

Extracted from the incident date.

Used for trend analysis.

---

### Incident Month

Extracted from the incident date.

Used for seasonal analysis.

---

### Complaint Year

Extracted from the complaint filing date.

Used to compare reporting behaviour across years.

---

### Reporting Delay Days

Calculated as:

Reporting Delay = Complaint Date − Incident Date

This feature measures how long customers waited before submitting complaints.

---

### Severity Category

A new categorical variable was engineered based on crash, fire, injury, and fatality information.

Possible categories include:

- Complaint
- Crash
- Injury
- Fire
- Fatal

This engineered feature later became the target variable for Machine Learning classification.

---

## 5.4 Benefits of Feature Engineering

Feature engineering significantly enhanced the analytical capabilities of the dataset.

The engineered variables enabled:

- Time-series analysis.
- Complaint trend analysis.
- Reporting behaviour analysis.
- Severity classification.
- Predictive Machine Learning.

Without these engineered variables, many later analyses would not have been possible.

---

## 5.5 Data Export

After preprocessing was completed, the cleaned dataset was exported as:

```text
cleaned_vehicle_complaints.csv
```

This cleaned dataset served as the primary input for all subsequent project phases, including SQL analysis, AI-assisted complaint intelligence, NLP, Machine Learning, and Power BI dashboard development.

---

## 5.6 Chapter Summary

This chapter transformed raw customer complaint data into a structured analytical dataset suitable for advanced analytics.

Data cleaning improved overall data quality, while feature engineering introduced new variables that supported trend analysis, predictive modeling, and business intelligence.

The next chapter presents the Exploratory Data Analysis (EDA), where the cleaned dataset is examined to identify complaint trends, manufacturer performance, component reliability, and other key manufacturing quality insights.


# Chapter 6 — Exploratory Data Analysis (EDA)

## 6.1 Introduction

After cleaning and preprocessing the dataset, Exploratory Data Analysis (EDA) was performed to better understand the characteristics of the customer complaint data and identify meaningful manufacturing quality insights.

EDA is one of the most important stages of any data analytics project because it enables analysts to discover trends, detect anomalies, understand relationships among variables, and generate hypotheses before applying advanced analytical techniques.

In this project, EDA was used to examine complaint distributions, manufacturer performance, component reliability, reporting behaviour, complaint severity, and temporal trends.

The findings obtained during this phase guided the subsequent SQL Business Analytics, Artificial Intelligence, Natural Language Processing, and Machine Learning analyses.

---

# 6.2 Objectives

The objectives of the Exploratory Data Analysis phase were to:

- Understand the overall complaint distribution.
- Identify manufacturers receiving the highest complaint volumes.
- Determine the most frequently reported vehicle components.
- Examine complaint severity categories.
- Investigate complaint trends over time.
- Analyse customer reporting behaviour.
- Explore relationships between numerical variables.
- Generate business insights for manufacturing quality improvement.

---

# 6.3 Complaint Distribution by Manufacturer

## Objective

Vehicle manufacturers differ significantly in production volume, market share, and product complexity. Analysing complaint counts by manufacturer provides an overview of customer-reported quality issues across different companies.

---

## Methodology

Complaint records were grouped by manufacturer and the total number of complaints was calculated for each manufacturer.

A horizontal bar chart was created to visualise the manufacturers with the highest complaint volumes.

---

## Findings

The analysis revealed that complaint volumes were concentrated among a relatively small number of manufacturers.

The leading manufacturers included:

- Ford Motor Company
- General Motors
- Chrysler (FCA US LLC)
- Honda
- Hyundai
- Toyota
- Nissan
- Kia
- Subaru
- Volkswagen

These manufacturers consistently recorded the highest complaint frequencies within the dataset.

---

## Business Interpretation

Complaint volume alone does not necessarily indicate poor manufacturing quality because larger manufacturers naturally sell more vehicles.

However, consistently high complaint counts justify further engineering investigations to determine whether recurring quality issues exist within particular vehicle platforms or components.

---

# 6.4 Complaint Distribution by Vehicle Component

## Objective

Understanding which vehicle systems generate the largest number of customer complaints enables manufacturers to prioritise engineering investigations and quality improvement initiatives.

---

## Methodology

Complaint records were grouped according to the reported vehicle component.

The frequency of complaints for each component was calculated and visualised using a bar chart.

---

## Findings

Engine-related complaints represented the largest proportion of customer complaints.

Other frequently reported components included:

- Power Train
- Electrical System
- Steering
- Service Brakes
- Fuel / Propulsion System
- Air Bags
- Visibility
- Suspension
- Structure

---

## Business Interpretation

The dominance of engine and powertrain complaints suggests that manufacturers should prioritise these systems during reliability testing, supplier quality management, and product improvement initiatives.

Safety-critical components such as steering, braking, and airbags also require continuous monitoring because failures within these systems may directly affect customer safety.

---

# 6.5 Complaint Severity Distribution

## Objective

Not every customer complaint represents the same level of risk.

Severity analysis was performed to understand the proportion of routine complaints compared with more serious safety incidents.

---

## Methodology

The engineered **severityCategory** variable was used to classify complaints into:

- Complaint
- Crash
- Injury
- Fire
- Fatal

A donut chart was created to visualise the distribution of complaint severity.

---

## Findings

The analysis demonstrated that:

- Routine complaints represented the overwhelming majority of records.
- Injury-related complaints occurred far less frequently.
- Crash-related complaints represented only a small proportion.
- Fire-related complaints were comparatively rare.
- Fatal complaints were extremely uncommon.

---

## Business Interpretation

Although severe incidents account for only a small percentage of complaints, they require immediate engineering investigation due to their significant safety implications.

Manufacturers should prioritise complaints involving crashes, fires, injuries, and fatalities regardless of overall complaint frequency.

---

# 6.6 Complaint Trend Analysis

## Objective

Understanding how complaint volumes change over time enables manufacturers to identify emerging quality issues and evaluate long-term product reliability.

---

## Methodology

Complaint records were grouped according to the engineered **incidentYear** feature.

The yearly complaint totals were visualised using a line chart.

---

## Findings

Complaint volumes generally increased over time.

The most substantial growth occurred during the more recent years included within the dataset.

Possible explanations include:

- Increased vehicle ownership.
- Greater customer awareness.
- Improved online reporting systems.
- Increasing vehicle complexity.

---

## Business Interpretation

Manufacturers should continuously monitor complaint trends because sudden increases may indicate emerging product quality issues requiring immediate engineering investigation.

Trend analysis also enables organisations to evaluate the effectiveness of quality improvement initiatives over time.

---

# 6.7 Reporting Delay Analysis

## Objective

Customers often submit complaints days, months, or even years after an incident occurs.

Understanding reporting behaviour provides insight into how quickly quality issues become visible to manufacturers.

---

## Methodology

The engineered **reportingDelayDays** variable was analysed using descriptive statistics and histograms.

---

## Findings

The reporting delay distribution exhibited considerable variability.

Many complaints were submitted relatively soon after the incident.

However, a substantial number of complaints were filed months or years later.

The distribution was highly right-skewed, indicating that while most customers report incidents promptly, some delay reporting for extended periods.

---

## Business Interpretation

Long reporting delays may postpone engineering investigations and delay corrective actions.

Monitoring reporting behaviour enables manufacturers to identify product defects that develop gradually rather than occurring immediately after purchase.

---

# 6.8 Correlation Analysis

## Objective

Correlation analysis was performed to investigate relationships between numerical variables.

Understanding these relationships supports feature selection for Machine Learning and provides insight into manufacturing quality factors.

---

## Methodology

Pearson correlation coefficients were calculated for numerical variables including:

- Number of Injuries
- Number of Deaths
- Reporting Delay
- Incident Year
- Complaint Year

The results were visualised using a correlation heatmap.

---

## Findings

Overall, relatively weak correlations were observed between the numerical variables.

The strongest positive relationship existed between:

- Number of Injuries
- Number of Deaths

Reporting delay exhibited minimal correlation with the remaining variables.

---

## Business Interpretation

The weak correlations indicate that complaint severity cannot be explained by a single numerical variable.

Instead, manufacturing quality issues arise from complex interactions involving vehicle design, component reliability, customer behaviour, and operating conditions.

---

# 6.9 Statistical Summary

## Objective

Descriptive statistics were generated to understand the distribution of numerical variables.

---

## Methodology

Summary statistics including:

- Mean
- Median
- Standard Deviation
- Minimum
- Maximum
- Quartiles

were calculated using Pandas.

---

## Findings

The statistical summaries confirmed substantial variability within reporting delays and incident characteristics.

Most complaints involved no injuries or fatalities, resulting in highly skewed distributions for these variables.

---

## Business Interpretation

Descriptive statistics provide valuable context for interpreting subsequent analyses and selecting appropriate Machine Learning algorithms.

---

# 6.10 Key Findings

The Exploratory Data Analysis produced several important manufacturing insights.

The analysis revealed that:

- Engine-related complaints dominate the dataset.
- Powertrain, steering, braking, and electrical systems account for a substantial proportion of complaints.
- Complaint volumes have generally increased over time.
- Most complaints involve routine quality issues.
- Serious safety incidents remain comparatively rare.
- Customer reporting behaviour varies considerably.
- Numerical variables exhibit relatively weak linear relationships.

These findings guided the SQL analyses, AI-assisted complaint interpretation, Natural Language Processing, and Machine Learning phases.

---

# 6.11 Chapter Summary

This chapter transformed the cleaned complaint dataset into meaningful manufacturing quality insights through descriptive statistics and visual analytics.

Exploratory Data Analysis identified recurring product quality issues, complaint trends, manufacturer performance, and reporting behaviour while providing the analytical foundation for the remaining project phases.

The next chapter introduces SQL Business Analytics, where structured database queries are used to answer key manufacturing business questions and generate operational business intelligence.


# Chapter 11 — Results and Discussion

## 11.1 Introduction

This chapter consolidates the findings obtained from the various analytical phases of the project. Rather than examining each technique independently, the discussion focuses on how Exploratory Data Analysis, SQL Business Analytics, Artificial Intelligence, Natural Language Processing, and Machine Learning complement one another to provide a comprehensive understanding of manufacturing quality issues.

The integration of multiple analytical techniques enables a more complete interpretation of customer complaint data than any individual method alone.

---

# 11.2 Summary of Exploratory Data Analysis

The Exploratory Data Analysis phase established the statistical foundation for the project.

Several important observations emerged from the analysis:

- Complaint volumes increased over time.
- Engine systems generated the largest number of complaints.
- Powertrain, steering, braking, and electrical systems were among the most frequently reported components.
- Most complaints were classified as routine complaints.
- Safety-related incidents such as crashes, fires, injuries, and fatalities represented a relatively small proportion of the dataset.
- Reporting delays varied considerably between complaints.

These findings identified the principal areas requiring further investigation and guided the remaining analytical phases.

---

# 11.3 Summary of SQL Business Analytics

SQL Business Analytics transformed structured complaint records into operational business intelligence.

The SQL analyses successfully answered several manufacturing questions, including:

- Which manufacturers receive the highest complaint volumes?
- Which vehicle components fail most frequently?
- Which manufacturers exhibit comparatively higher crash rates?
- How have complaint volumes changed over time?
- Which vehicle models generate the largest complaint counts?
- How long do customers wait before reporting incidents?

These analyses demonstrated how relational databases can efficiently support manufacturing quality reporting and decision-making.

---

# 11.4 Summary of AI-Assisted Complaint Intelligence

Artificial Intelligence significantly expanded the analytical capabilities of the project by interpreting customer-written complaint narratives.

Unlike traditional statistical techniques, the Large Language Model analysed the meaning of customer complaints and generated structured engineering summaries.

The AI consistently identified recurring issues involving:

- Engine failures
- Oil system failures
- Cooling system defects
- Sudden loss of power
- Engine overheating
- Limp mode activation
- Warning indicators

The AI also generated engineering recommendations including:

- Improve engine durability.
- Strengthen cooling systems.
- Enhance predictive diagnostics.
- Improve supplier quality control.

These findings closely aligned with the results obtained through Exploratory Data Analysis and SQL Business Analytics.

---

# 11.5 Summary of Natural Language Processing

Natural Language Processing systematically analysed more than 270,000 complaint narratives.

The NLP pipeline included:

- Text Cleaning
- Tokenization
- Stopword Removal
- Lemmatization
- Word Frequency Analysis
- Bigram Analysis
- TF-IDF
- Topic Modeling

The analyses consistently identified recurring engineering terminology involving:

- Engine
- Failure
- Warning
- Brake
- Steering
- Recall
- Repair
- Oil

Topic Modeling further revealed recurring complaint themes associated with engine systems, braking systems, steering components, electrical failures, and dealership repairs.

These findings strongly supported the conclusions generated by both AI and structured analytics.

---

# 11.6 Summary of Machine Learning

Machine Learning introduced predictive capabilities into the manufacturing quality analytics framework.

Three supervised learning algorithms were developed:

- Logistic Regression
- Random Forest
- XGBoost

The models achieved the following results:

| Model | Accuracy | Precision | Recall | F1 Score |
|---------|----------|-----------|--------|----------|
| Logistic Regression | 93.90% | 92.20% | 93.90% | 91.73% |
| Random Forest | 95.17% | 94.59% | 95.17% | 93.64% |
| **XGBoost** | **96.13%** | **95.42%** | **96.13%** | **95.49%** |

XGBoost demonstrated the highest predictive performance and was therefore selected as the final classification model.

---

# 11.7 Integration of Findings

One of the strengths of this project is the integration of multiple analytical techniques.

Each phase contributed unique insights:

| Analytical Phase | Contribution |
|------------------|--------------|
| Exploratory Data Analysis | Statistical understanding |
| SQL | Business intelligence |
| Artificial Intelligence | Engineering interpretation |
| Natural Language Processing | Text analytics |
| Machine Learning | Predictive analytics |

Rather than functioning independently, these analytical approaches complemented one another and collectively transformed customer complaint data into actionable manufacturing intelligence.

---

# 11.8 Achievement of Project Objectives

The project successfully achieved all initially defined objectives.

The completed framework successfully:

- Cleaned and prepared real-world complaint data.
- Performed exploratory statistical analysis.
- Answered business questions using SQL.
- Applied Artificial Intelligence to customer complaints.
- Performed Natural Language Processing.
- Developed predictive Machine Learning models.
- Selected XGBoost as the preferred predictive algorithm.

Overall, the project demonstrates the practical application of modern analytics technologies within manufacturing quality management.

---

# 11.9 Business Impact

The completed analytical framework provides several practical benefits.

### Manufacturing Benefits

- Faster engineering investigations.
- Earlier identification of recurring defects.
- Better product quality monitoring.
- Improved supplier quality management.

### Operational Benefits

- Reduced manual complaint review.
- Automated complaint prioritization.
- Improved reporting capabilities.
- Better engineering resource allocation.

### Customer Benefits

- Improved product reliability.
- Increased vehicle safety.
- Better warranty support.
- Faster identification of safety issues.

---

# 11.10 Chapter Summary

This chapter integrated the findings from all analytical phases and demonstrated how structured analytics, Artificial Intelligence, Natural Language Processing, and Machine Learning complement one another.

The project successfully transformed customer complaint data into actionable manufacturing intelligence capable of supporting engineering investigations, product quality improvement, and executive decision-making.

The following chapter presents business recommendations derived from the analytical findings.


# Chapter 12 — Business Recommendations

## 12.1 Introduction

The analytical findings generated throughout this project provide several opportunities for improving manufacturing quality management.

The recommendations presented in this chapter are based on the combined findings obtained through Exploratory Data Analysis, SQL Business Analytics, Artificial Intelligence, Natural Language Processing, and Machine Learning.

These recommendations are intended to assist manufacturing organizations in improving product quality, enhancing customer safety, reducing warranty costs, and supporting data-driven engineering decisions.

---

# 12.2 Improve Engine Reliability

Engine-related complaints represented the largest proportion of customer complaints across the dataset.

Recurring issues included:

- Engine failure
- Engine stalling
- Sudden loss of power
- Oil pump failure
- Bearing failure
- Camshaft wear
- Timing chain problems

Manufacturers should prioritize improving engine reliability through:

- Improved component durability
- Better lubrication systems
- Enhanced cooling system design
- More extensive endurance testing

Reducing engine failures would significantly improve customer satisfaction while reducing warranty claims.

---

# 12.3 Strengthen Predictive Quality Monitoring

Manufacturers should move from reactive quality management toward predictive quality monitoring.

Machine Learning models such as XGBoost demonstrated excellent performance in automatically classifying complaint severity.

Predictive models can assist engineering teams by:

- Prioritizing high-risk complaints
- Identifying emerging defect patterns
- Accelerating engineering investigations
- Supporting proactive quality management

---

# 12.4 Integrate Artificial Intelligence into Complaint Review

Customer complaint narratives contain valuable engineering information that is difficult to analyse manually.

Large Language Models should be integrated into manufacturing quality systems to:

- Automatically summarize complaints
- Identify likely root causes
- Recommend engineering actions
- Highlight safety-critical incidents
- Assist quality engineers during investigations

AI should function as an engineering decision-support tool rather than replacing human expertise.

---

# 12.5 Expand Natural Language Processing

Natural Language Processing successfully identified recurring engineering terminology and hidden complaint themes.

Manufacturers should continuously monitor customer complaint narratives using NLP techniques such as:

- Word Frequency Analysis
- Topic Modeling
- TF-IDF
- Bigram Analysis

Automated textual monitoring enables earlier detection of recurring quality issues before they become widespread.

---

# 12.6 Improve Early Warning Systems

Several complaints described failures occurring without prior warning.

Manufacturers should improve onboard diagnostic systems capable of detecting:

- Oil pressure degradation
- Cooling system failures
- Bearing wear
- Timing system failures
- Engine overheating

Earlier detection can reduce catastrophic failures while improving customer safety.

---

# 12.7 Enhance Data Integration

Customer complaint databases should be integrated with additional organizational data sources, including:

- Warranty claims
- Dealer repair records
- Recall databases
- Vehicle maintenance histories
- Sensor telemetry (where available)

Integrated datasets provide a more comprehensive understanding of product quality throughout the vehicle lifecycle.

---

# 12.8 Develop Executive Dashboards

Manufacturing managers require rapid access to quality information.

Interactive Power BI dashboards should be used to monitor:

- Complaint trends
- Manufacturer performance
- Component reliability
- Complaint severity
- Predictive analytics
- AI-generated engineering insights

Business Intelligence dashboards improve decision-making by transforming complex analytical outputs into accessible visual information.

---

# 12.9 Chapter Summary

The recommendations presented in this chapter demonstrate how manufacturing organizations can leverage modern analytics technologies to improve product quality, customer safety, and engineering efficiency.

The following chapter discusses the limitations of the current project.

---

# Chapter 13 — Project Limitations

## 13.1 Introduction

Although this project successfully developed an end-to-end manufacturing quality analytics framework, several limitations should be acknowledged.

Recognizing these limitations provides context for interpreting the analytical results and identifies opportunities for future improvement.

---

# 13.2 Dataset Limitations

The project relied entirely on publicly available customer complaint data obtained from the National Highway Traffic Safety Administration (NHTSA).

Although valuable, customer complaints may contain:

- Subjective descriptions
- Incomplete information
- Reporting inconsistencies
- Delayed submissions
- Duplicate descriptions of similar issues

Consequently, complaint narratives should not be interpreted as confirmed engineering diagnoses.

---

# 13.3 Class Imbalance

The Machine Learning dataset exhibited severe class imbalance.

Routine complaints represented the overwhelming majority of observations, while Fatal complaints were extremely rare.

This imbalance reduced predictive performance for minority classes despite strong overall accuracy.

Future work may employ techniques such as SMOTE or class weighting to improve minority class prediction.

---

# 13.4 Artificial Intelligence Limitations

AI-generated engineering recommendations represent informed hypotheses rather than confirmed root causes.

Large Language Models cannot physically inspect vehicle components or validate engineering failures.

Consequently:

- AI recommendations should support engineering investigations.
- Final engineering decisions should always involve qualified domain experts.

---

# 13.5 Natural Language Processing Limitations

Natural Language Processing identifies statistical language patterns rather than engineering causality.

Customer narratives may contain:

- Ambiguous terminology
- Spelling errors
- Inconsistent descriptions
- Missing contextual information

Although preprocessing improves text quality, some information loss is unavoidable.

---

# 13.6 Machine Learning Limitations

Several Machine Learning limitations should be acknowledged.

The models were trained using historical complaint data.

Future complaint patterns may evolve due to:

- New vehicle technologies
- Product redesigns
- Regulatory changes
- Customer behaviour

Periodic retraining will therefore be necessary.

---

# 13.7 Chapter Summary

Despite these limitations, the project successfully demonstrates the practical value of combining structured analytics, Artificial Intelligence, Natural Language Processing, and Machine Learning within manufacturing quality management.

The following chapter outlines opportunities for extending this work.

---

# Chapter 14 — Future Work

## 14.1 Introduction

The analytical framework developed throughout this project provides a strong foundation for future research and industrial implementation.

Several enhancements could further improve predictive performance, analytical capabilities, and business value.

---

# 14.2 Deep Learning

Future work may investigate Deep Learning architectures including:

- Artificial Neural Networks
- Recurrent Neural Networks
- Transformer-based models

These models may improve prediction accuracy for complex complaint patterns.

---

# 14.3 Transformer-Based NLP

Future Natural Language Processing analyses may replace traditional bag-of-words techniques with transformer-based language models such as:

- BERT
- RoBERTa
- DistilBERT

These models capture contextual language information more effectively than traditional NLP approaches.

---

# 14.4 Hyperparameter Optimization

Although the Machine Learning models produced strong results, additional performance improvements may be achieved through:

- Grid Search
- Random Search
- Bayesian Optimization

Optimized model parameters may improve predictive accuracy and generalization.

---

# 14.5 Real-Time Analytics

Future manufacturing systems could analyse customer complaints as they are submitted.

Real-time complaint monitoring would enable:

- Immediate defect detection
- Faster engineering response
- Automated quality alerts
- Dynamic dashboard updates

---

# 14.6 Predictive Maintenance

Future studies could integrate:

- Vehicle sensor data
- IoT devices
- Warranty records
- Maintenance histories

Such integration would support predictive maintenance and early failure detection.

---

# 14.7 Power BI Service Deployment

The interactive Power BI dashboard developed as part of this project can be published using Microsoft Power BI Service.

Cloud deployment would enable:

- Executive dashboards
- Mobile access
- Scheduled data refresh
- Organization-wide reporting

---

# 14.8 Automated Recall Detection

Machine Learning and Artificial Intelligence may be extended to automatically identify complaint clusters that indicate emerging recall candidates.

Such systems could assist manufacturers in identifying safety issues before large-scale failures occur.

---

# 14.9 Chapter Summary

Future research should continue integrating Artificial Intelligence, Machine Learning, Natural Language Processing, and Business Intelligence to create increasingly intelligent manufacturing quality monitoring systems.

---

# Chapter 15 — Final Conclusion

## 15.1 Conclusion

This project successfully demonstrated the development of an end-to-end Manufacturing Quality Analytics framework using real-world customer complaint data obtained from the National Highway Traffic Safety Administration (NHTSA).

The project integrated multiple analytical techniques into a unified workflow, including:

- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis
- SQL Business Analytics
- AI-Assisted Complaint Intelligence
- Natural Language Processing
- Machine Learning
- Power BI Business Intelligence

Exploratory Data Analysis identified major complaint trends involving engine systems, powertrains, steering, braking, and electrical components.

SQL transformed structured complaint records into operational business intelligence by answering practical manufacturing questions.

Artificial Intelligence successfully interpreted customer-written complaint narratives and generated engineering recommendations.

Natural Language Processing extracted recurring terminology and hidden complaint themes from more than 270,000 complaint narratives.

Machine Learning introduced predictive capabilities by automatically classifying complaint severity.

Among the evaluated algorithms, XGBoost achieved the strongest performance with:

- Accuracy: **96.13%**
- Precision: **95.42%**
- Recall: **96.13%**
- F1 Score: **95.49%**

The project demonstrates how combining traditional analytics with Artificial Intelligence and Machine Learning enables manufacturing organizations to transform customer complaint data into actionable engineering intelligence.

The developed analytical framework supports engineering investigations, product quality improvement, predictive analytics, and executive decision-making.

Overall, this project illustrates the growing importance of data-driven quality management and demonstrates the practical application of modern analytics technologies within the manufacturing industry.



# Repository Structure

The project follows a modular folder structure to improve readability, maintainability, and reproducibility.

```text
AI-Powered-Manufacturing-Quality-Analytics/
│
├── README.md
├── PROJECT_REPORT.md
├── requirements.txt
├── LICENSE
├── .gitignore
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
│   ├── 01_Data_Preprocessing_EDA.ipynb
│   ├── 06_SQL_Business_Analytics.ipynb
│   ├── 07_AI_Assisted_Complaint_Intelligence.ipynb
│   ├── 08_Natural_Language_Processing.ipynb
│   ├── 09_Machine_Learning.ipynb
│   └── 10_Conclusion_and_Future_Work.ipynb
│
├── dashboard/
│   └── Manufacturing_Quality_Dashboard.pbix
│
├── images/
│
├── presentation/
│
└── NHTSA_DATASET/
```

---

# Installation Guide

## Prerequisites

Before running this project, ensure the following software is installed:

- Python 3.11 or later
- Jupyter Notebook or JupyterLab
- Power BI Desktop
- SQLite
- Git (optional)

---

## Clone the Repository

```bash
git clone https://github.com/<your-username>/AI-Powered-Manufacturing-Quality-Analytics.git

cd AI-Powered-Manufacturing-Quality-Analytics
```

---

## Install Required Packages

```bash
pip install -r requirements.txt
```

---

## Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks in numerical order.

---

# Project Workflow

The project follows the CRISP-DM methodology and an end-to-end analytics workflow.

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

# Skills Demonstrated

This project demonstrates practical experience in the following areas.

## Programming

- Python
- SQL

---

## Data Processing

- Data Cleaning
- Data Wrangling
- Feature Engineering
- Data Transformation

---

## Data Analysis

- Exploratory Data Analysis
- Statistical Analysis
- Business Analytics

---

## Database

- SQLite
- SQL Queries
- Database Design

---

## Artificial Intelligence

- Prompt Engineering
- Large Language Models (LLMs)
- AI-Assisted Complaint Analysis

---

## Natural Language Processing

- Text Cleaning
- Tokenization
- Stopword Removal
- Lemmatization
- Word Frequency Analysis
- Bigram Analysis
- TF-IDF
- Topic Modeling

---

## Machine Learning

- Logistic Regression
- Random Forest
- XGBoost
- Model Evaluation
- Classification Metrics
- Confusion Matrix Analysis

---

## Business Intelligence

- Power BI
- KPI Design
- Dashboard Development
- Executive Reporting

---

# Key Project Outcomes

The project successfully achieved the following outcomes.

- Developed an end-to-end manufacturing quality analytics pipeline.
- Cleaned and processed more than 270,000 customer complaint records.
- Performed comprehensive exploratory data analysis.
- Answered manufacturing business questions using SQL.
- Applied Artificial Intelligence to interpret complaint narratives.
- Extracted hidden complaint themes using Natural Language Processing.
- Developed predictive Machine Learning models for complaint severity classification.
- Selected XGBoost as the best-performing classification model with an accuracy of **96.13%**.
- Designed an interactive Power BI dashboard for executive decision-making.

---

# References

## Dataset

National Highway Traffic Safety Administration (NHTSA).

Vehicle Owner Complaint Database.

https://www.nhtsa.gov/

---

## Python Libraries

McKinney, W.

*Python for Data Analysis.*

O'Reilly Media.

---

Pandas Documentation

https://pandas.pydata.org/

---

NumPy Documentation

https://numpy.org/

---

Matplotlib Documentation

https://matplotlib.org/

---

## Machine Learning

Pedregosa, F., et al.

Scikit-learn: Machine Learning in Python.

Journal of Machine Learning Research.

https://scikit-learn.org/

---

Chen, T., & Guestrin, C.

XGBoost: A Scalable Tree Boosting System.

Proceedings of the 22nd ACM SIGKDD Conference.

https://xgboost.readthedocs.io/

---

## Natural Language Processing

Bird, S., Klein, E., & Loper, E.

Natural Language Processing with Python.

O'Reilly Media.

https://www.nltk.org/

---

Blei, D., Ng, A., & Jordan, M.

Latent Dirichlet Allocation.

Journal of Machine Learning Research.

---

## Artificial Intelligence

OpenAI.

OpenAI API Documentation.

https://platform.openai.com/docs

---

## Business Intelligence

Microsoft.

Power BI Documentation.

https://learn.microsoft.com/power-bi/

---

## Database

SQLite Documentation.

https://sqlite.org/

---

# Acknowledgements

This project was developed as part of an academic study in Manufacturing Quality Analytics.

The project integrates multiple analytical disciplines including Data Analytics, Artificial Intelligence, Natural Language Processing, Machine Learning, SQL, and Business Intelligence to demonstrate how modern technologies can support manufacturing quality management.

Special acknowledgement is given to:

- National Highway Traffic Safety Administration (NHTSA) for providing publicly available vehicle complaint data.
- Open-source Python community for developing the analytical libraries used throughout this project.
- Microsoft for providing Power BI Desktop for business intelligence and dashboard development.

---

# Final Remarks

This project demonstrates a complete end-to-end data analytics solution for manufacturing quality management.

By combining structured data analysis, Artificial Intelligence, Natural Language Processing, Machine Learning, SQL, and Business Intelligence, the project transforms raw customer complaint data into actionable engineering insights.

The resulting analytical framework can support product quality improvement, predictive maintenance, engineering investigations, and executive decision-making while demonstrating practical skills relevant to Data Analytics, Business Intelligence, and Machine Learning roles.

---

**End of Report**