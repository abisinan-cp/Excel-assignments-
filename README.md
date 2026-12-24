<img width="1200" height="300" alt="excel-banner-2" src="https://github.com/user-attachments/assets/61b4ca61-be7c-4af9-b158-d8bb54ef0a3e" />

<p align="center">
<img src="https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel">
<img src="https://img.shields.io/badge/Pivot_Tables-0f2a22?style=for-the-badge" alt="Pivot Tables">
<img src="https://img.shields.io/badge/Dashboard-21a366?style=for-the-badge" alt="Dashboard">
</p>

Four Excel workbooks that follow the path of an analyst: **explore** data, **clean** it, **normalize** it and **turn it into insights**.

## 📂 Projects

| # | Workbook | What it covers |
|---|----------|----------------|
| 1 | [Data Exploration](1_Data_Exploration.xlsx) | `SUM`, `AVERAGE`, `MIN`, `MAX`, `SUMIF`, `COUNTIF`, `IF`, `LEFT`/`MID`/`RIGHT`, `VLOOKUP`, `RANK` |
| 2 | [Data Cleaning & Transformation](2_Data_Cleaning_and_Transformation.xlsx) | Missing values, typos, duplicates, `TRIM`, `PROPER`, `SUBSTITUTE`, validation, conditional formatting |
| 3 | [Normalization](1_Normalization_exercise.xlsx) | Splitting a 1,000-row flat table into student, project, guide and phase details |
| 4 | [Patient Insurance Analysis](patient_insurance_synthetic.xlsx) | Data modelling, lookups, pivot tables, slicer and dashboard |

## 🧹 Cleaning in Action

<p align="center"><img src="assets/cleaning.gif" alt="Raw values changing into cleaned values" width="90%"></p>

## 🗂️ Normalization

```mermaid
flowchart LR
    A[Flat table<br>1,000 rows] --> B[Student details]
    A --> C[Guide details]
    A --> D[Project details]
    A --> E[Phase tracking]
```

## 🏥 Patient Insurance Insights

<p align="center"><img src="assets/insights.gif" alt="Animated bar charts of patient records" width="90%"></p>

| 💰 Total billed | 🚭 Non-tobacco users | 📍 Top region | 📅 Top month |
|:---:|:---:|:---:|:---:|
| **15,142,499.63** | **1,147** | **ZN2014** | **September** |

The workbook's dashboard also compares:
- Cancer history between tobacco users and non-users
- Billed amounts across weight and diabetes status
- Surgeries and HbA1c by organ transplant history
- Average billing by facility tier and region

> ℹ️ The patient data is **synthetic** and used for practice only. The animations are illustrations built from the workbook values, not screen recordings.

## 🚀 How to Use

1. Download or clone this repository.
2. Open a workbook in Microsoft Excel (desktop is best for slicers and pivot tables).
3. Read the **Instructions** sheet in workbooks 1 and 2, then check the formulas.

## 👤 Author

**Abisinan** · BCom Finance graduate · Data Analyst student at Route Upskill Academy

[![GitHub](https://img.shields.io/badge/GitHub-abisinan--cp-181717?logo=github)](https://github.com/abisinan-cp)
[![Email](https://img.shields.io/badge/Email-abisinan.cp@gmail.com-D14836?logo=gmail&logoColor=white)](mailto:abisinan.cp@gmail.com)

⭐ *If you found this useful, give the repo a star!*
