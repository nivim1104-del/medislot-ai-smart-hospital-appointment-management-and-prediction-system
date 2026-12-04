# MediSlot AI: Smart Hospital Appointment Management and Prediction System

**Sprint 1: Exploratory Data Analysis (EDA)**

## Project Overview

MediSlot AI is a healthcare appointment analysis project focused on understanding patient attendance and missed appointments. Sprint 1 examines the **Medical Appointments No-Show** dataset using Python to identify patterns associated with missed therapy appointments and prepare a clean dataset for the planned machine-learning stage.

The current sprint covers data loading, understanding, cleaning, exploratory data analysis, and visualization. The Random Forest model, reminders, application, and waiting-list recommendations are planned for later sprints; they are not presented here as completed features.

## Industry

**Healthcare – Hospital and clinic appointment management**

Healthcare providers manage scheduled appointments that use clinician time, rooms, and administrative resources. Analysis of historical appointment records can help reveal when and where appointment slots are more likely to go unused.

## Problem Statement

Patients sometimes miss scheduled appointments. Missed slots can waste clinicians' available time, make it harder for other patients to access appointments, under-use hospital resources, and increase administrative work. Manual appointment management also makes it difficult to identify patterns that could help staff prioritize reminders.

In the analyzed dataset, **4,678 of 46,672 appointments (10.02%)** were recorded as no-shows.

## Project Objectives

1. Examine the dataset structure, data types, missing values, and duplicates.
2. Clean and transform the appointment data for analysis.
3. Measure the no-show rate and understand the target-class distribution.
4. Explore no-show patterns across appointment timing, specialty, age, location, and weather.
5. Identify potential features, data leakage, and evaluation priorities for the planned Random Forest model.

## Dataset Information

| **Item**             | **Details**                                                                                               |
| -------------------- | --------------------------------------------------------------------------------------------------------- |
| Dataset name         | Medical Appointments No-Show                                                                              |
| Source               | Mendeley Data                                                                                             |
| File format          | CSV                                                                                                       |
| Raw dataset size     | 49,593 rows × 26 columns                                                                                  |
| Cleaned dataset size | 46,672 rows × 23 columns                                                                                  |
| Period covered       | 20 June 2016 to 25 February 2022                                                                          |
| Record description   | One row per therapy appointment, with patient, appointment, daily weather details, and attendance outcome |

### Important Features

- **Target:** `no_show` (`yes` = did not attend), `no_show_reason`
- **Appointment:** `specialty`, `appointment_date`, `appointment_time`, `appointment_shift`, `appointment_month`, `appointment_year`, `entry_service_date`
- **Patient:** `gender`, `age`, `date_of_birth`, `disability`, `city`, `icd`, `patient_needs_companion`, `under_12_years_old`, `over_60_years_old`
- **Weather:** `average_temp_day`, `max_temp_day`, `average_rain_day`, `max_rain_day`, `rainy_day_before`, `storm_day_before`, `rain_intensity`, `heat_intensity`

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

**Industry Selection → Problem Identification → Dataset Collection → Data Cleaning → Data Transformation → Data Analysis → Data Visualization → Insights → Recommendations**

## Data Collection and Understanding

The public CSV dataset was obtained from Mendeley Data and loaded using `pandas.read_csv`. The original data was retained as `raw_df`, and analysis was performed on a copy.

Initial inspection found:

- Raw shape: **49,593 rows × 26 columns**
- **15 text columns** (including three dates initially stored as text) and **11 numeric columns**
- Eight columns contained missing values.
- The largest missing-value proportions were `no_show_reason` (96.5%), `icd` (78.4%), and `age` (20.9%).
- There were **2,921 exact duplicate rows** (5.89%).
- The target column `no_show` had no missing values.

## Data Cleaning and Transformation

The following steps were performed:

1. Removed 2,921 exact duplicate rows, reducing the dataset from 49,593 to 46,672 rows.
2. Stripped whitespace and converted selected text labels to lowercase, including gender, no-show, disability, city, shift, and weather labels.
3. Converted `appointment_date`, `date_of_birth`, and `entry_service_date` to datetime.
4. Set 812 negative `waiting_days` values to missing. No age above 120 was found; 84 ages over 100 were retained.
5. Created `appointment_day`, `weekday`, `month_num`, `hour`, `waiting_days`, and `age_group`.
6. Dropped 10 columns, including `no_show_reason` (identified as leakage), `icd`, raw date/time fields, `date_of_birth`, age flags, and helper columns.
7. Filled missing numeric values with the median and missing categorical values with `"Unknown"`.

**Final cleaned dataset:** 46,672 rows × 23 columns, with no remaining missing values after the described filling step.

**Remaining data-quality items noted in the project:** 885 identical rows remain after columns were dropped, and some `entry_service_date` errors result in very large `waiting_days` values. These items remain open for review.

## Data Analysis and Visualization

The project used Pandas operations such as `value_counts`, `groupby`, `crosstab`, `describe`, and `isnull`. NumPy was used for missing-value handling, age-group bins, and IQR outlier bounds. Matplotlib and Seaborn were used for count plots, histograms, box plots, and heatmaps.

The following analysis types were performed:

- **Distribution analysis:** appointment attendance class balance and patient age distribution.
- **Trend analysis:** no-show rates by weekday, month, and appointment hour.
- **Category analysis:** appointment patterns by specialty, city, and shift.
- **Correlation analysis:** relationships among numeric features using a correlation heatmap.

### Findings Recorded in the EDA

- There were **41,994 attended appointments** and **4,678 no-shows** in the cleaned dataset.
- The age distribution peaked around ages 10–12, with a thin tail extending to 110.
- The no-show rate was highest on Sunday (13.7%) and lowest on Tuesday (8.9%) among the weekdays shown.
- The 17:00 appointment hour had a 12.6% no-show rate; 18:00 had 7.1%.
- The afternoon shift had a 10.3% no-show rate compared with 9.7% in the morning.
- Speech therapy and psychotherapy each had approximately 11,400 appointments; Itajaí had approximately 19,800 appointments.
- About 67% of appointments were in speech therapy, psychotherapy, or physiotherapy.
- About 48% of rows were for patients aged 12 or under; the median age was 11.
- Weather patterns showed weak associations overall in the analysis. Heavy cold had a 16.0% no-show rate compared with 8.7% for mild conditions.
- The correlation analysis found that `age` and `over_60` correlated at 0.84, `under_12` and `patient_needs_companion` at 0.86, and `rainy_day_before` and `storm_day_before` at 1.0. `waiting_days` had no correlation above 0.07 with the other numeric features discussed.

These are observations from this dataset and should be interpreted as associations, not proof of cause and effect. The specialty comparison excluded `"sem especialidade"` from the highest/lowest comparison because it had only 57 records (22.8% no-show).

## Key Insights

1. The cleaned dataset's no-show rate was **10.02%**, so the target classes were imbalanced.
2. Sunday and the 17:00 appointment hour had higher no-show rates among the compared time groups.
3. Appointment volume was concentrated in a small number of therapy specialties and in Itajaí.
4. The dataset contained a substantial proportion of young patients: approximately 48% were aged 12 or under, and the median age was 11.
5. Weather variables showed weak relationships with no-show rates overall, although the heavy-cold category stood out in the reported comparison.
6. `no_show_reason` was 96.5% missing and was excluded because it was identified as leakage.
7. The correlation results highlighted overlapping features, including the identical values of `rainy_day_before` and `storm_day_before`.

## Recommendations

Based on the Sprint 1 findings:

- Evaluate the planned model using recall, precision, F1-score, and ROC-AUC for the no-show class rather than accuracy alone.
- Use a stratified train/test split and consider class weights for the approximately 10% no-show minority class.
- Exclude `no_show_reason` from model inputs because it is leakage.
- Keep only one of `rainy_day_before` and `storm_day_before` because they were perfectly correlated in this dataset.
- Review extreme `waiting_days` values associated with incorrect `entry_service_date` values.
- Consider weekday, hour, month, specialty, and age features for the next modeling stage.
- Describe observed patterns as associations, not causes.

## Planned Future Work

The next planned stage is to develop and evaluate a **Random Forest Classifier** for no-show prediction. Later planned application features include a Streamlit interface, FastAPI, MySQL, SMS or WhatsApp reminders, and waiting-list recommendations. These are future-scope items, not completed Sprint 1 deliverables.

## Visualization Screenshots

The following image filenames are visible in the project folder screenshot:

### Category Analysis

[Category Analysis](https://private-user-images.githubusercontent.com/242010123/729517005-88ce6462-d0a9-4a00-b014-869fd7f13298.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTYzODMyMTMsIm5iZiI6MTc5NjM4MjkxMywicGF0aCI6Ii8yNDIwMTAxMjMvNzI5NTE3MDA1LTg4Y2U2NDYyLWQwYTktNGEwMC1iMDE0LTg2OWZkN2YxMzI5OC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjA0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIwNFQxMTE1MTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xZjI5ODM5NDgzMWY1M2I4NWExYWM5NjBkMjhmNTZmYmRhMWNiOTkwZGI3M2M1YzcxNGViZTA4MGU2MDRkNTBhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.OSXRWmCDRdd_vdscDiOoEe3UZ-etgdn_jxfht5CUouM)

### Correlation Analysis

[Correlation Analysi](https://private-user-images.githubusercontent.com/242010123/729517149-280fd07a-242e-41ba-9d3d-48b643778264.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTYzODMyMTMsIm5iZiI6MTc5NjM4MjkxMywicGF0aCI6Ii8yNDIwMTAxMjMvNzI5NTE3MTQ5LTI4MGZkMDdhLTI0MmUtNDFiYS05ZDNkLTQ4YjY0Mzc3ODI2NC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjA0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIwNFQxMTE1MTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jZWQ5MTFkZTFkYWMzODczNjJjOTVhMzU0NWE0YmY0NWVhNjE5ODVlNGNiZWVjMmFmNzU5ZjMyOWVjYmRkMDgxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.wajpLU8VC2ioj66skSE5sxrhH41AXNKRdlilopp-Seg)

### Trend Analysis

[Trend Analysis](https://private-user-images.githubusercontent.com/242010123/729517312-ae7c0428-9f65-4f73-b426-962a99a93877.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTYzODMyMTMsIm5iZiI6MTc5NjM4MjkxMywicGF0aCI6Ii8yNDIwMTAxMjMvNzI5NTE3MzEyLWFlN2MwNDI4LTlmNjUtNGY3My1iNDI2LTk2MmE5OWE5Mzg3Ny5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjA0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIwNFQxMTE1MTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00YjAzYTk4MDAzZmMyMzQ5MTBiYmZkZDZlZWZhYTkzZGJmZGZhYjYyNTZkNmRmODA1Mjg3MTBkMzE5ZmY4NDg5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.UR-oij7xxT9_yxZ93i8digBEMczsGsSD4gDa0HxKuC8)

### Distribution Analysis

[Distribution Analysis¶](https://private-user-images.githubusercontent.com/242010123/729520508-74ee68ee-b693-43fa-880a-b630706ee29a.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTYzODMyMTMsIm5iZiI6MTc5NjM4MjkxMywicGF0aCI6Ii8yNDIwMTAxMjMvNzI5NTIwNTA4LTc0ZWU2OGVlLWI2OTMtNDNmYS04ODBhLWI2MzA3MDZlZTI5YS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjA0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIwNFQxMTE1MTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hYTBkMWRiYmJhMWUxODlmZTQxMjg1YjgxZDg1YzdlMzk1ZjMzNjQxYWJmM2YwODFhYzczODY4YjEzMjFjODQzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.MuKlJiDceCQOOTdAI1o8HI0lQK-vTsNqv9UlLTDwB84)

## Project Folder Structure

The following structure is based on the supplied VS Code project screenshot. Some notebook and documentation filenames are truncated in that screenshot, so they are described by purpose rather than guessed.

```
MediSlot-AI/
│
├── Dataset/
│   ├── raw_dataset.csv
│   └── cleaned_dataset.csv
│
├── Documentation/
│   └── [Sprint 1 EDA documentation file]
│
├── Notebook/
│   └── data_analysis_EDA.ipynb
│
├── Python/
│   ├── 01_Data_Loading.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── [Exploratory Analysis notebook]
│   └── [Data Visualization notebook]
│
├── Visualizations/
│   ├── Category Analysis.png
│   ├── Correlation Analysis.png
│   ├── [Distribution Analysis image]
│   ├── Trend Analysis.png
│   └── Visualization.ipynb
│
└── README.md

```

## Author

- **Name:** Nivetha M
- **Student ID:** AF05313369
- **Organization:** Anudip Foundation
- **Course:** AIML
- **Batch Code:** ANP-D7444