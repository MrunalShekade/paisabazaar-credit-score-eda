# Paisabazaar Credit Score Analysis

## Overview
Exploratory Data Analysis (EDA) of 100,000 customer financial records from Paisabazaar to identify key factors influencing credit score categories — Good, Standard, and Poor.

## Business Objective
To analyze customer financial behavior and identify the major drivers of creditworthiness, enabling more accurate credit risk assessment and lending decisions.

## Dataset
- 100,000 rows, 28 features
- Features include income, debt levels, payment patterns, credit history, and credit score categories

## Tools & Libraries
- Python, Pandas, NumPy
- Matplotlib, Seaborn
- Google Colab

## Analysis Structure
- **Univariate Analysis** — Distribution of individual variables
- **Bivariate Analysis** — Relationships between pairs of variables
- **Multivariate Analysis** — Interactions across three or more variables
- **Correlation Heatmap & Pair Plot** — Feature relationships and redundancy

## Key Findings
- Payment delay behavior and outstanding debt are the strongest indicators of poor creditworthiness
- Minimum payment compliance is a misleading positive signal — those customers actually show higher delays and worse credit outcomes
- Credit history age is the strongest protective variable — negatively correlated with almost every risk indicator
- Income and occupation alone are insufficient predictors — behavioral factors matter more
- Annual Income and Monthly Inhand Salary are perfectly correlated (1.00) and redundant features

## Project Notebook
[View Full Notebook](https://github.com/MrunalShekade/paisabazaar-credit-score-eda/blob/main/Pisabazaar_Credit_Score_Analysis.ipynb)
