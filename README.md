# Titanic Survival Prediction – Kaggle Competition  
**End-to-End Machine Learning Pipeline | First Kaggle Submission**

[![Kaggle](https://img.shields.io/badge/Kaggle-Competition-blue?logo=kaggle)](https://www.kaggle.com/competitions/titanic)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Final Result (Current)
| Metric           | Value     | Leaderboard Rank |
|------------------|-----------|------------------|
| Public Score     | **0.76076**   | 13993 / 16818 (~Top 83%) |
| Model            | Random Forest | Baseline         |

> **Goal:** Reach **Top 10% (0.82+)** in the next iterations  
> Currently working on advanced feature engineering & XGBoost

## Project Overview
This is my first Kaggle competition submission — a complete machine learning pipeline for the famous Titanic dataset.

**Tasks completed:**
- Exploratory Data Analysis (EDA)
- Handling missing values
- Feature engineering (`FamilySize`, `IsAlone`, `Title` extraction)
- Encoding categorical variables
- Training a baseline model
- Generating and submitting predictions

## Key Features Engineered
| Feature       | Description                              |
|---------------|------------------------------------------|
| `FamilySize`  | `SibSp + Parch + 1`                      |
| `IsAlone`     | 1 if passenger is alone, 0 otherwise     |
| `Title`       | Extracted from Name (Mr, Mrs, Miss, etc.)|
| `Age`         | Imputed with median                      |
| `Embarked`    | Filled missing values with mode ('S')    |

## Repository Structure
├── data/
│   ├── train.csv
│   └── test.csv
├── notebooks/
│   └── titanic_eda_and_model.ipynb    ← Full pipeline + visualizations
├── submissions/
│   └── submission_v1_0.76076.csv      ← My first Kaggle submission
├── requirements.txt
└── README.md

## How to Run
```bash
# Clone the repository
git clone https://github.com/yourusername/Titanic-Kaggle.git
cd Titanic-Kaggle

# Install dependencies
pip install -r requirements.txt

# Open the notebook
jupyter notebook notebooks/titanic_eda_and_model.ipynb
