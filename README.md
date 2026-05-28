Readme — Frailty Prediction Pipeline

Predicting physical frailty in adults aged 20–65 using NHANES data and XGBoost
Master 1 Big Data & IA — JUNIA ISEN


Project Overview:

The project is an end-to-end machine learning pipeline built on the NHANES 2021–2023 survey dataset. It processes 347 variables from a national health cohort to classify individuals into three frailty categories — Robust, Pre-frail, and Frail — and identifies the key risk factors driving each transition using SHAP values.
The pipeline covers every stage of a real-world data science project: raw data ingestion, quality assessment, cleaning, feature engineering, statistical analysis, predictive modeling, and interpretability.

 Authors
Damia - Ryan - Maxime - Juliette - Titouan - Micipssa

🗂️ Repository Structure
📁 TEMPORORME/
├── NHANES_avec_XGBoost.Rmd   # Main pipeline (R Markdown)
├── NHANES_Export_Complet_20_65.csv  # Input dataset (not included — see Data section)
└── README.md

 Pipeline Stages
1.  Data Loading

Full ingestion of the raw NHANES dataset (347 columns, all as character to avoid parsing loss)
Universal replacement of NHANES missing codes (7777, 9999, Don't know, Refused, etc.) with NA

2. Missing Data Analysis

Per-column NA rate computation with tiered classification:

> 60% → dropped
20–60% → imputation required
5–20% → light imputation
< 5% → OK


Visual distribution of missingness across all 347 variables

3.  Cleaning Pipeline (6 steps)
StepAction1Drop columns with > 60% NA2Auto-type detection (numeric, HH:MM → minutes, Yes/No → binary)3Binary encoding of Yes/No/Borderline variables4Age filtering: 20–65 years5Winsorization at 1%–99% (robust outlier handling)6Imputation: median for numeric, mode for binary/categorical

5.  Feature Engineering

Demographics: Sex, Ethnicity, Education, Marital status, Income ratio
Anthropometrics: Height (in → cm), Weight (lbs → kg), BMI, BMI category
Lifestyle: Sedentary minutes, sleep duration (weekdays & weekends), sleep deprivation flag
Mental health: PHQ-9 depression score (9-item, 0–27), depression severity category, fatigue flag
Comorbidities: Hypertension, Diabetes, Coronary artery disease, Stroke, Smoking — summed into a comorbidity score
Nutritional deficits: Vitamins (D, B12, C, E), Iron, Calcium, Folate, Omega-3 — binary deficit flags

5.  Statistical Analysis

Descriptive statistics by frailty category and sex
Distribution visualizations (BMI, sleep, income, depression scores)
Correlation analysis between frailty score and key variables
Comparative analysis: Robust vs Pre-frail vs Frail across all dimensions

6. XGBoost Modeling
Two classification tasks:

Task 1: Robust vs Pre-frail (early risk detection)
Task 2: Pre-frail vs Frail (severity progression)

Model configuration:
rparams <- list(
  booster          = "gbtree",
  objective        = "binary:logistic",
  eval_metric      = "auc",
  eta              = 0.05,
  max_depth        = 4,
  subsample        = 0.8,
  colsample_bytree = 0.8,
  min_child_weight = 5,
  early_stopping_rounds = 30
)
Stratified subgroup analysis (SHAP values normalized as % of total risk contribution):

Full population
By sex: Males / Females
By age group: 20–29 / 30–49 / 50–65


 Dependencies
rpkgs <- c(
  "tidyverse", "kableExtra", "patchwork", "ggthemes",
  "naniar", "randomForest", "infotheo", "writexl",
  "fastDummies", "mice", "corrr", "skimr", "lubridate",
  "xgboost", "caret"
)
All packages are auto-installed at runtime if not already present.

 Data
The input file NHANES_Export_Complet_20_65.csv is derived from the NHANES 2021–2023 public dataset (CDC).
Due to file size, it is not included in this repository. To reproduce the analysis:

Download the relevant NHANES modules from the CDC website
Merge and export to CSV with the expected column structure
Place the file in the same directory as the .Rmd file
Update the chemin variable in the chargement chunk


 How to Run
r# In RStudio:
rmarkdown::render("NHANES_avec_XGBoost.Rmd")

# Or use the Knit button in RStudio
The output is a self-contained HTML report with:

Interactive table of contents
All plots and tables rendered inline
Code folding enabled


 Key Results

XGBoost models trained on nutritional deficit scores, depression (PHQ-9), sedentary time, BMI, and comorbidities
SHAP analysis reveals different risk profiles by sex and age group
Early frailty risk (Robust → Pre-frail) driven primarily by lifestyle and nutritional factors
Advanced frailty progression (Pre-frail → Frail) more strongly associated with clinical comorbidities


 License
Academic project — JUNIA ISEN, Master 1 Big Data & IA, 2025-2026.
NHANES data is public domain (CDC / U.S. Department of Health and Human Services).
