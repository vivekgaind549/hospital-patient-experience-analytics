# 🏥 Hospital Patient Experience & Operations Analytics

> **Repository name:** `hospital-patient-experience-analytics`  
> **GitHub description:** 🏥 Explore 100 hospital interaction records with patient-experience labels, operational priorities, SLA targets, and dashboard-ready features. 📊

## 📌 Project overview

This repository contains a small, structured hospital-interaction dataset designed for healthcare analytics and machine-learning practice. Each row represents a patient-related interaction scenario and includes operational context, priority and SLA information, short issue and follow-up text, patient-experience labels, and workflow flags.

The dataset can support exploratory data analysis, patient-experience classification exercises, operational trend analysis, and the development of an Excel dashboard. The accompanying Word document describes a proposed dashboard workbook and its expected sheets, KPIs, charts, formulas, and formatting requirements.

**Important:** The supplied files do not include a trained machine-learning model or a completed Excel dashboard. This README describes the dataset and the dashboard brief, not completed model or dashboard results.

## 📁 Repository contents

| File | Description |
|---|---|
| `Hospital_100_Patients_ML_Dataset.csv` | Main dataset containing 100 records and 29 columns. |
| `New Microsoft Word Document.docx` | Project brief describing the requested Excel dashboard. Consider renaming it to `dashboard-requirements.docx` for a cleaner repository. |
| `README.md` | Project overview, dataset profile, data dictionary, and usage notes. |

## 📊 Dataset at a glance

| Measure | Value |
|---|---:|
| Records | 100 |
| Columns | 29 |
| Date range in file | 2026-01-01 to 2026-12-24 |
| Distinct scenarios | 20 |
| Responsible departments | 9 |
| Negative experience labels | 55 (55%) |
| Neutral / operational labels | 45 (45%) |
| High-priority records | 55 (55%) |
| Medium-priority records | 45 (45%) |
| Weekend records | 29 (29%) |
| Average target SLA | 20.25 minutes |
| Record origins | 99 `PDF Transcript`; 1 `Synthetic Completion (Cycle 5)` |

The 20 scenarios each appear five times in this dataset. The `Target_Is_Negative` column is a binary target: `1` indicates a negative experience label and `0` indicates a neutral / operational label.

## 🧾 Data dictionary

The descriptions below are based on the supplied column names and observed values.

### 🪪 Record identifiers and date fields

| Column | Description | Type |
|---|---|---|
| `Patient_ID` | Patient-style record identifier (for example, `PAT-001`). | Text |
| `Record_ID` | Interaction record identifier (for example, `SIM-001`). | Text |
| `Record_Origin` | Origin label recorded for the interaction. | Text / category |
| `Interaction_Date` | Date associated with the interaction. | Date (stored as text in the CSV) |
| `Month_Num` | Month number from 1 to 12. | Integer |
| `Quarter` | Calendar quarter label (`Q1`–`Q4`). | Category |
| `Day_of_Week` | Day of the week for the interaction. | Category |
| `Is_Weekend` | Weekend indicator (`1` = weekend, `0` = weekday). | Binary integer |
| `Interaction_Hour` | Hour value associated with the interaction. | Integer |
| `Shift` | Operational shift label, such as Morning, Afternoon, or Evening. | Category |

### 🏥 Scenario and operational classification

| Column | Description | Type |
|---|---|---|
| `Scenario` | Patient interaction or operational scenario. | Category |
| `Variant` | Scenario variation number. | Integer |
| `Main_Domain` | Main healthcare or operational issue domain. | Category |
| `Sub_Category_1` | First-level issue subcategory. | Category |
| `Sub_Category_2` | Second-level issue subcategory; frequently blank. | Category / missing values |
| `Responsible_Department` | Department associated with the issue or follow-up. | Category |
| `Priority_Level` | Priority label (`High` or `Medium`). | Category |
| `Priority_Score` | Numeric priority score used in the dataset. | Integer |
| `Target_SLA_Minutes` | Target service-level response or resolution time, in minutes. | Integer |

### 🗣️ Interaction and communication fields

| Column | Description | Type |
|---|---|---|
| `Nurse_Opening_Style` | Label describing the nurse's opening / communication style. | Category |
| `Doctor_Opening_Style` | Label describing the doctor's opening / communication style. | Category |
| `Dialogue_Word_Count` | Word count associated with the dialogue. | Integer |
| `Issue_Word_Count` | Word count associated with the issue description. | Integer |
| `Issue_Summary_Text` | Short text summary of the issue. | Text |
| `Suggested_Follow_Up_Text` | Suggested operational or safety follow-up action. | Text |

### ✅ Flags and target fields

| Column | Description | Type |
|---|---|---|
| `Patient_Informed_Flag` | Indicates whether the patient was informed (`1` = yes in the supplied data). | Binary integer |
| `Structured_Handover_Flag` | Indicates whether structured handover was recorded (`1` = yes in the supplied data). | Binary integer |
| `Patient_Experience_Signal` | Patient-experience outcome label (`Negative` or `Neutral / operational`). | Category / label |
| `Target_Is_Negative` | Binary target derived consistently from the experience label (`1` = Negative; `0` = Neutral / operational). | Binary integer / target |

## 🔎 Data quality notes

Review these points before drawing conclusions or training a model:

1. **Sparse field:** `Sub_Category_2` contains 90 missing values out of 100 (90% missing). Treat it carefully; do not assume the blanks mean the same thing as a genuine category.
2. **Constant fields:** `Patient_Informed_Flag` and `Structured_Handover_Flag` are `1` for all 100 records. They do not distinguish records and will not be useful as predictive features unless more varied data becomes available.
3. **Mixed record origin:** 99 rows are labelled `PDF Transcript`; one row (`PAT-100` / `SIM-100`) is labelled `Synthetic Completion (Cycle 5)`. Keep track of this provenance difference during analysis.
4. **Date validation:** The file spans 2026-01-01 through 2026-12-24. As of 2026-12-09, dates later than 2026-12-09 are future-dated; verify them with the source before treating them as historical observations.
5. **Potential target leakage:** `Patient_Experience_Signal` maps exactly to `Target_Is_Negative` in the supplied 100 rows. Do not include `Patient_Experience_Signal` as an input feature when predicting `Target_Is_Negative`, because it directly reveals the target.
6. **Repeated scenario structure:** Every one of the 20 scenarios appears five times. Check whether records represent independent observations before using random train/test splits or interpreting model performance.
7. **Limited variation:** The dataset contains only 100 records and has a narrow, deliberately structured set of categories and numeric values. Findings should be treated as practice / exploratory results, not as evidence of hospital-wide performance.

The supplied file has no completely duplicated rows, and `Patient_ID`, `Record_ID`, and `Interaction_Date` are each unique in the 100-row dataset. These checks do not establish that the records are real-world, independent, or representative.

## 🎯 Suggested analysis and learning activities

- 📈 Explore negative versus neutral / operational experience patterns by month, quarter, day, shift, department, priority, and scenario.
- ⏱️ Compare target SLA minutes across departments, priorities, and scenarios.
- 🧭 Review high-priority issues and the departments most frequently associated with them.
- 📝 Explore issue summaries and suggested follow-up text as examples for text preprocessing and feature engineering.
- 🤖 Practice binary classification using `Target_Is_Negative`, while preventing target leakage and considering the dataset's small size and provenance.

## 📊 Excel dashboard scope in the project brief

The accompanying brief requests a workbook with four sheets:

1. **Dashboard** — a navy title bar, 12 KPI cards, 12–15 charts grouped by topic, and automatically updating key insights.
2. **Analysis** — summary tables for dimensions such as month, quarter, day, shift, hour, department, priority, SLA band, and scenario.
3. **Data** — the raw data with date values, filters, a frozen header row, and banded rows.
4. **Notes & Dictionary** — column descriptions, data types, missing and distinct counts, and data-quality notes.

The brief also requests formulas that cover future rows through row 1,000, consistent Arial styling, a navy / teal / red palette, and a formula-error and layout review.

## 🚀 Getting started

You can inspect the CSV using Python and pandas:

```python
import pandas as pd

# Load the dataset
df = pd.read_csv("Hospital_100_Patients_ML_Dataset.csv")

# Parse the interaction date
df["Interaction_Date"] = pd.to_datetime(
    df["Interaction_Date"], errors="coerce"
)

# Basic overview
print(df.shape)
print(df.head())
print(df["Patient_Experience_Signal"].value_counts(dropna=False))
print(df.isna().sum().sort_values(ascending=False))
```

## ⚠️ Responsible use

This is a small learning and analytics dataset. Do not use it to make clinical decisions, assess individual staff performance, or generalize to a hospital population without source verification, governance review, and suitable validation. Confirm data provenance, date validity, intended use, and privacy requirements before sharing or operational deployment.

## 📜 License

No license was included with the supplied files. Add an appropriate license only after confirming that you have the rights to distribute the dataset and accompanying materials. Until then, do not assume that public reuse is permitted.
