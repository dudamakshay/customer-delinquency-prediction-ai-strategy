# Customer Delinquency Prediction & AI-Powered Collections Strategy

## Project Overview

This project was completed as part of the Tata GenAI Powered Data Analytics Job Simulation.

The objective was to analyze customer financial behavior, identify delinquency risk, and design an AI-powered collections strategy that improves repayment outcomes while maintaining fairness, transparency, and regulatory compliance.

---

## Business Problem

Financial institutions face significant challenges when customers fail to make payments on time. Delinquent accounts increase operational costs and financial losses.

The goal of this project is to:

* Identify customers likely to miss payments
* Understand the factors driving delinquency
* Develop a predictive risk assessment approach
* Recommend business actions to reduce delinquency
* Design a responsible AI-powered collections strategy

---

## Dataset Overview

The dataset contains customer financial and behavioral information, including:

* Income
* Credit Score
* Credit Utilization
* Missed Payments
* Loan Balance
* Debt-to-Income Ratio
* Employment Status
* Account Tenure
* Payment History (Month 1–6)

### Dataset Preparation

The dataset was cleaned before analysis:

* Missing Income values filled using Median
* Missing Loan Balance values filled using Median
* Missing Credit Score values filled using Mean
* Employment Status values standardized
* Invalid columns removed
* Dataset checked for duplicates and consistency

---

# Task 1 – Exploratory Data Analysis (EDA)

## Objective

Explore the dataset, identify data quality issues, and discover patterns associated with delinquency risk.

## Key Findings

### Payment History

Customers with multiple missed payments showed significantly higher delinquency risk.

### Credit Utilization

High credit utilization indicated financial stress and increased likelihood of repayment issues.

### Debt-to-Income Ratio

Customers with higher debt obligations relative to income demonstrated greater repayment difficulty.

### Overall Insight

Past payment behavior was identified as the strongest predictor of future delinquency.

---

# Task 2 – Predictive Model Plan

## Recommended Model

**Logistic Regression**

## Why Logistic Regression?

* Suitable for binary classification problems
* Easy to interpret and explain
* Generates probability-based predictions
* Commonly used in financial risk assessment

## Features Used

* Income
* Credit Score
* Credit Utilization
* Loan Balance
* Debt-to-Income Ratio
* Employment Status
* Account Tenure
* Payment History

## Risk Segmentation

| Risk Level  | Probability |
| ----------- | ----------- |
| High Risk   | > 0.70      |
| Medium Risk | 0.40 – 0.70 |
| Low Risk    | < 0.40      |

## Evaluation Metrics

* Accuracy
* Precision
* Recall

---

# Task 3 – Business Recommendations

## Key Insight

Customers with:

* Multiple missed payments
* High credit utilization
* High debt-to-income ratios

were identified as the highest-risk segments.

## Recommendation

Implement a targeted **6-week SMS outreach program** focused on high-risk customers.

## Expected Benefits

* Reduced delinquency rates
* Improved repayment behavior
* Better collections efficiency
* Enhanced customer engagement

## SMART Recommendation Framework

### Specific

Target high-risk customers.

### Measurable

Reduce delinquency by 10–12%.

### Actionable

Use existing communication channels.

### Relevant

Addresses the main causes of delinquency.

### Time-Bound

Pilot program duration of six weeks.

---

# Task 4 – AI-Powered Collections Strategy

## System Workflow

**Inputs → Decision Logic → Actions → Learning Loop**

### Inputs

Customer information used by the system:

* Payment history
* Credit utilization
* Credit score
* Income
* Debt-to-income ratio

### Decision Logic

The system combines:

* AI risk predictions
* Business rules
* Customer segmentation

### Actions

| Risk Level  | Action                 |
| ----------- | ---------------------- |
| Low Risk    | Payment Reminder       |
| Medium Risk | Payment Plan Support   |
| High Risk   | Human Agent Escalation |

### Learning Loop

The system continuously:

* Tracks repayment outcomes
* Measures intervention effectiveness
* Improves future decisions

---

# Role of Agentic AI

## Autonomous Activities

* Customer segmentation
* Risk scoring
* Reminder generation
* Next-best-action recommendations

## Human Oversight

* Hardship plan approvals
* High-impact decisions
* Compliance review
* Exception handling

---

# Responsible AI Principles

This solution incorporates:

### Fairness

Prevent biased treatment of customers.

### Explainability

Provide understandable reasons for predictions.

### Transparency

Ensure stakeholders can understand decision-making.

### Compliance

Follow applicable financial regulations.

### Human-in-the-Loop

Maintain human oversight for critical decisions.

---

# Recommended Visualizations

* Missed Payments vs Delinquency Risk
* Credit Utilization vs Delinquency Risk
* Debt-to-Income Ratio vs Delinquency Risk
* Employment Status vs Delinquency
* Credit Score Distribution

---

# Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Predictive Analytics
* Logistic Regression
* Business Analysis
* Data Storytelling
* Responsible AI
* Stakeholder Communication

---

# Project Outcome

This project demonstrates how data analytics and AI can be combined to proactively identify delinquency risk, improve collections performance, and support responsible decision-making.

The final solution integrates:

* Data-driven insights
* Predictive modeling
* Business recommendations
* Responsible AI principles

to create measurable business value while maintaining customer trust.

---

## Repository Contents

* Cleaned Dataset
* Project Report
* Presentation Slides
* Certificate of Completion
* Supporting Documentation

---

### Author

**D. Akshay**
