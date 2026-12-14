# 🧪 E-Commerce Landing Page A/B Test Analysis

> Frequentist hypothesis testing, bootstrap simulation, and logistic regression on 290K+ user sessions.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white) ![Statsmodels](https://img.shields.io/badge/Statsmodels-Z--Test_&_Logit-0EA5E9?style=flat-square) ![Status](https://img.shields.io/badge/Decision-Keep_Old_Page-F59E0B?style=flat-square)

![🧪 E-Commerce Landing Page A/B Test Analysis](assets/hero_visual.png)

## 📌 Overview
Evaluates whether an e-commerce company should roll out a redesigned landing page. Using probability analysis, 10,000-iteration null hypothesis simulation, a proportions z-test, and country-level logistic regression with interaction terms, all four methods converge on failing to reject the null hypothesis.

## 📊 Key Metrics & Findings
| Metric | Value |
| :--- | :--- |
| **Clean Unique Users** | 290,584 |
| **Control Conversion (Old Page)** | 12.04% |
| **Treatment Conversion (New Page)** | 11.88% |
| **Two-Sided p-value (Logit)** | 0.190 (not statistically significant at α = 0.05) |
| **Business Decision** | Do not launch new page; no statistically significant lift across US/UK/CA |

## 🏗️ Workflow Architecture
```mermaid
flowchart LR
    A[ab_data.csv + countries.csv] --> B[Data Cleaning<br/>Drop Mismatched & Duplicate IDs]
    B --> C[10,000x Bootstrap<br/>Null Simulation]
    B --> D[Two-Sample Z-Test]
    B --> E[Statsmodels Logistic<br/>Regression + Country Interaction]
    C & D & E --> F[Recommendation:<br/>Retain Control Page]
```

## 🔧 Code Quality & Fixes Applied
- Fixed `subprocess.call(['python', ...])` to use `sys.executable` for cross-platform Python 3 compatibility.
- Removed `.ipynb_checkpoints/` clutter and added `.gitignore`.

## 📂 Repository Structure
```text
Analyze_ab_test_results/
├── assets/hero_visual.png
├── Analyze_ab_test_results_notebook.ipynb
├── Analyze_ab_test_results_notebook.html
├── ab_data.csv
├── countries.csv
└── README.md
```

## 🚀 Quick Start
```bash
pip install pandas numpy matplotlib statsmodels jupyter
jupyter notebook Analyze_ab_test_results_notebook.ipynb
```
