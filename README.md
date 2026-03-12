# Heathcare-Data-Warehouse-OLAP-Analysis
# Healthcare Data Warehouse and OLAP Analysis

## Overview
This project demonstrates the design and implementation of a **Healthcare Data Warehouse** using a **Star Schema**. The dataset contains information about patients, doctors, hospitals, diagnoses, and treatment costs. The goal is to perform **ETL operations and OLAP analysis** to gain meaningful healthcare insights.

## Objectives
- Clean and preprocess healthcare data
- Implement ETL (Extract, Transform, Load) using Python
- Design a Star Schema data warehouse
- Perform OLAP operations for analytical insights
- Create visualizations and a dashboard for data analysis

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab
- Canva (for dashboard design)

## Data Warehouse Schema
The data warehouse follows a **Star Schema** structure with:

**Fact Table**
- Fact_Treatment

**Dimension Tables**
- Dim_Patient
- Dim_Doctor
- Dim_Hospital
- Dim_Date

## Key Visualizations
- Patients per Hospital
- Doctor Workload
- Gender Distribution
- Average Treatment Cost by Hospital
- Age Distribution of Patients
- Hospital vs Disease Heatmap
- Treatment Cost Box Plot

## OLAP Operations
The project demonstrates several OLAP operations including:
- Slice
- Dice
- Roll-up
- Drill-down
- Pivot Analysis

## Insights
The analysis helps identify:
- Hospital workload patterns
- Doctor performance
- Patient demographics
- Treatment cost variations across hospitals and diseases

## Conclusion
This project shows how **data warehousing and OLAP analysis** can help organize and analyze healthcare data efficiently, enabling better decision-making through data-driven insights.
