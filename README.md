# Vaccine Shortage Risk Analytics

An end-to-end data science and business intelligence project for analysing vaccine supply conditions and predicting potential shortage risks.

The project combines synthetic healthcare data, Microsoft Fabric AutoML, Power BI, Power Query, and DAX to support data-driven vaccine allocation decisions.

> **Important:** This is an academic case study using synthetic data. It is not an official World Health Organization system and is not affiliated with or endorsed by WHO.

![Dashboard overview](images/dashboard_overview.png)

## Project Overview

Healthcare organisations must distribute limited vaccine supplies across regions with different population sizes, disease activity, vaccination coverage, stock levels, and delivery conditions.

This project develops a decision-support solution that:

- Analyses historical vaccine-supply reports.
- Identifies regions and vaccine types with potential shortage pressure.
- Predicts whether a report is at high risk of vaccine shortage.
- Compares predicted and actual shortage-risk labels.
- Applies the trained model to a separate dataset of new reports.
- Presents the results through an interactive Power BI dashboard.

## Project Objectives

- Improve visibility into vaccine stock and shortage conditions.
- Support more efficient vaccine allocation.
- Reduce unnecessary surplus and potential vaccine waste.
- Identify areas that may require earlier replenishment.
- Combine descriptive, diagnostic, and predictive analytics.
- Present technical model outputs in a format suitable for operational decision-making.

## Dataset

The project uses a synthetic dataset containing approximately 2,500 monthly district-level vaccine reports.

The target variable is a binary shortage-risk label:

| Label | Meaning |
|---|---|
| `High` | The report indicates a high risk of vaccine shortage |
| `Not High` | The report does not indicate a high shortage risk |

## Repository Contents

```text
vaccine-shortage-risk-analytics/
├── dashboard/
│   └── vaccine_shortage_dashboard.pbix
├── data/
│   ├── vaccine_reports.csv
│   ├── vaccination_predictions_evaluation.csv
│   └── vaccination_new_predictions.csv
├── images/
│   └── dashboard_overview.png
├── notebooks/
│   └── vaccine_automl_notebook.ipynb
├── .gitignore
└── README.md
```

## Project Workflow

1. Business understanding
2. Data understanding
3. Data preparation in Power Query
4. Binary classification using Microsoft Fabric AutoML
5. Actual-versus-predicted evaluation
6. Power BI dashboard development

## Dashboard Features

- Average vaccination coverage KPI
- Shortage-risk rate KPI
- Stock-status categories
- Disease-case trends
- Shortage risk by vaccine type
- Predicted high-risk counts
- Actual-versus-predicted risk comparison
- Region and date slicers

## Technologies Used

- Microsoft Fabric
- Fabric AutoML
- FLAML
- Python
- Pandas
- Power BI
- Power Query
- DAX
- Jupyter Notebook
- CSV

## Responsible Use

The predictions should support human decision-making rather than automatically control vaccine distribution.

Before real-world deployment, an organisation would need validated data, model monitoring, fairness testing, explainability, access controls, security safeguards, human review, and clear accountability.

## Limitations

- The dataset is synthetic.
- The results do not represent official WHO data.
- The model has not been validated in a real healthcare environment.
- Unexpected disease outbreaks may reduce prediction reliability.
- The project does not implement a live production pipeline.
- The model should not independently make vaccine-allocation decisions.

## Intended Use

This repository is intended for academic learning, data science experimentation, business intelligence development, Microsoft Fabric practice, Power BI development, and portfolio demonstration.

It is not intended for real vaccine allocation, healthcare policy, emergency response, or clinical decision-making.
