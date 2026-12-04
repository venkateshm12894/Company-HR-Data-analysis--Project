# [Project Title]
*A concise, descriptive title for your analysis.*

## 📖 Table of Contents
- [Project Overview](#-project-overview)
- [Data Source](#-data-source)
- [Tools & Technologies](#-tools--technologies)
- [Data Cleaning & Preparation](#-data-cleaning--preparation)
- [Exploratory Data Analysis (EDA)](#-exploratory-data-analysis-eda)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)
- [How to Use](#-how-to-use)

## 📊 Project Overview
This project focuses on analysing company HR datas using Python and Power BI.It helps HR department to understand about employee demographics, workforce distribution among various departments, performance of the employees in each department and joining trends across the years to derive useful insights and used for better decision making. 

## 🗂️ Data Source
UCI repository data source- This data contains 1000 records and 10 columns

## 🛠️ Tools & Technologies
- **Language:** Python (Pandas, NumPy, Seaborn) or R
- **Database:** SQL (PostgreSQL/MySQL)
- **Visualization:** Tableau, Power BI, or Matplotlib
- **Documentation:** Jupyter Notebook

## 🧹 Data Cleaning & Preparation
Detail the steps you took to make the data usable:
1.	Inspected dataset using head(), tail(), shape and info()
2.	Identified missing values using isnull() and isna()
3.	Removed leading and trailing spaces
4.	Standardised employee names
5.	Converted Age into numeric format
6.	Handled missing Age values
7.	Converted Salary into numeric format and handled missing values in the salary column
8.	Standardised Gender categories
9.	Converted Joining Date into datetime format
10.	Standardised Department names

## 🔍 Exploratory Data Analysis (EDA)
**Initial observation:**
- There are 1,000 records and 10 columns.
- All 10 columns have been imported as object data types.
- Age and Salary require numerical conversion.
- Joining Date requires datetime conversion.
- Several columns contain missing or inconsistent values.

**Missing value analysis: **
- Age has 159 missing records.
- Salary has 167 records represented by the text NAN
- Email has the highest number of missing records (390).
- Phone Number has 376 missing or blank records.
- Missing contact details may affect employee communication and reporting.
- Age contains the word thirty instead of the numerical value 30.
- Salary contains SIXTY THOUSAND instead of 60000.
- Joining Date uses multiple date formats.
- Phone numbers should remain strings, not numerical values, because they are identifiers.

## 💡 Key Insights
Insight 1 – Department-wise workforce distribution
●	Finance has the highest employee count (218).
●	Marketing has the lowest employee count (187).
●	Employee distribution is reasonably balanced across all five departments.
**Business interpretation**: Workforce distribution is relatively even. Management can review whether staffing levels are aligned with each department's workload and business objectives.

Insight 2 – Gender diversity
●	Male: 355 employees (35.5%).
●	Other: 332 employees (33.2%).
●	Female: 313 employees (31.3%).
**Business interpretation**: The dataset shows a relatively balanced gender distribution. HR should continue monitoring equal opportunities, representation and career development across all gender groups

Insight 3 – Employee joining trend
●	2023: 425 joining records.
●	2021: 385 joining records.
●	2018: 186 joining records.
Business interpretation: The dataset indicates higher employee joining activity in 2023. HR can investigate recruitment requirements, onboarding capacity and workforce planning during this period.

Insight 4 – Employee performance
●	Grade B is the most common grade (225 employees).
●	Grade F accounts for 201 employees.
●	Grade A accounts for 192 employees.
Business interpretation: There is an opportunity to investigate the reasons behind F-grade performance records and identify training or development requirements.

## 🚀 Recommendations
Based on the analysis, I recommend the following actions.

- **Employee performance **:	Investigate F-grade records and introduce performance improvement plans where appropriate.
- **Training** :	Conduct skill development programmes, particularly in departments with higher F-grade counts.
- **Recruitment **:	Review recruitment requirements based on department-wise workforce distribution.
- **Salary management** :	Review salary structures based on position, experience and performance.
- **Gender diversity** :	Continue monitoring gender representation and equal career opportunities.
- **Employee information** :	Improve collection of employee email addresses and phone numbers.
- **Workforce planning** : Analyse joining trends to plan future recruitment and onboarding.


## ⚙️ Final conclusion
The analysis demonstrates how data visualization and business intelligence tools can help HR management make informed, data-driven decisions. The two Power BI dashboards provide a clear understanding of workforce composition, salary distribution and employee performance.

By regularly monitoring these HR metrics and implementing the recommended improvements, the organization can strengthen workforce management, improve employee development and support better organizational performance.


