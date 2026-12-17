# Excel-Module-End-Project-Healthcare-Analysis-and-Insights
Healthcare Data Analysis and Interactive Dashboard using Microsoft Excel – Data Cleaning, Transformation, PivotTables, Data Visualization and Dashboard Creation

# Project Overview:
Problem Statement:
The healthcare industry generates vast amounts of data daily, providing valuable insights for healthcare providers and policymakers to improve patient care, allocate resources effectively and manage healthcare costs. This project aims to analyze a comprehensive healthcare dataset comprising medical examinations, hospitalization details, and customer profiles to extract insights into patient health profiles, medical histories, and healthcare costs. By exploring relationships between various health metrics, identifying trends, and visualizing key patterns, we aim to deliver actionable insights to healthcare stakeholders for informed decision-making through rigorous data cleaning, transformation, exploration, and analysis.

This project involves data cleaning, data transformation, data exploration, analysis and visualization using Microsoft Excel. An interactive dashboard was developed to present key insights and allow users to explore the data through slicers.

# Tools Used
- Microsoft Excel
- VLOOKUP
- Excel Functions
- Pivot Tables
- Pivot Charts
- Slicers
- Excel Dashboard

# Project Objectives

The main objectives of this project are:

- Clean and prepare healthcare data by identifying and handling missing values.
- Transform raw data into meaningful and structured information.
- Combine multiple datasets using Customer ID as the common key.
- Analyze patient health conditions and medical histories.
- Explore relationships between age, BMI, HbA1C, and healthcare charges.
- Compare healthcare expenses across different patient categories and hospital tiers.
- Create an interactive dashboard to present important findings.

# Project Steps
1. Data Cleaning
- Identified and checked missing values marked with '?' in the Medical Examinations and Hospitalization Details tables.
- Filled missing month values with September.
- Replaced missing year values with the average year rounded to the nearest integer.
- Identified the most frequently occurring values in the Smoker, Hospital Tier and City Tier columns and used them to fill missing values.
- Handled missing State ID values appropriately.
- Handled missing Customer ID values with 'Unknown'.

# 2. Data Transformation
- Split customer names into three separate columns: Title, First Name and Last Name.
- Converted the Number of Major Surgeries column into numerical data.
- Checked and addressed inconsistencies in the Heart Issues and Smoker columns.
- Created a new 'Weight Status' column based on BMI:
  - Below 18.5 – Underweight
  - 18.5 to 24.9 – Normal Weight
  - 25.0 to 29.9 – Overweight
  - 30.0 and above – Obesity
- Created a new 'Diabetes Status' column based on HbA1C:
  - Below 5.7 – Normal
  - 5.7 to 6.4 – Prediabetes
  - 6.5 and above – Diabetes
- Combined year, month and date into a Date of Birth column.
- Calculated customer age using 8 June 2023 as the reference date.
- Formatted healthcare charges as US Dollar currency.

# 3. Data Exploration, Analysis and Visualization

Combined the three original tables into a single Healthcare table using Customer ID as the common column and VLOOKUP.

The final dataset included relevant patient, medical, hospitalization, and healthcare expense details.

A. Pie/Donut Chart Analysis
- Examined the distribution of cancer history among smokers and non-smokers.
- Compared the total number of major surgeries and average HbA1C between patients with and without a history of transplants.

B. Column/Bar Chart Analysis
- Compared average healthcare charges across different Weight Status and Diabetes Status categories.
- Analyzed average healthcare charges for different hospital tiers across states.

C. Scatter Plot Analysis
- Explored the relationship between Age and BMI.
- Examined the relationship between Age and HbA1C.
- Analyzed the relationship between Age and healthcare charges.

# 4. Interactive Dashboard Creation

Developed an interactive Excel dashboard titled 'Healthcare Insights' to consolidate key findings and visualizations.

The dashboard includes:
- KPI cards displaying Total Patients, Total Charges, Average BMI, Average HbA1C, Average Age and Total Surgeries.
- Charts highlighting patient health conditions, medical history and healthcare expenses.
- Interactive slicers for Weight Status and Diabetes Status.
- Connected PivotTables and charts to support dynamic filtering and comparison.

# Key Learning Outcomes
- Gained practical experience in cleaning and transforming real-world structured data.
- Practiced Excel functions and lookup operations.
- Learned to summarize and analyze data using PivotTables.
- Developed data visualization skills using different chart types.
- Gained experience in designing an interactive Excel dashboard.

## Project Outcome
Successfully completed an end-to-end healthcare data analysis project using Microsoft Excel, transforming raw healthcare data into meaningful summaries, visualizations, and an interactive dashboard to support data-driven understanding of patient health and healthcare expenses.
