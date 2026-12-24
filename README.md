# 📊 Department-wise Employee Performance and Salary Analysis

## 📌 Project Overview

This project focuses on analysing employee data to understand workforce distribution, salary patterns, employee performance, job satisfaction, attendance, and training activities across different departments.

Using Python and its data analysis libraries, the project explores HR data, performs data cleaning and preprocessing, creates meaningful features, and identifies patterns through statistical analysis and interactive visualizations.

## 🎯 Project Objectives

- Analyse employee distribution across departments and gender categories.
- Compare average salaries across departments and experience levels.
- Understand the relationship between employee experience and salary.
- Examine employee performance and job satisfaction across departments.
- Analyse attendance and overtime patterns.
- Explore employee training hours and performance ratings.
- Identify workforce joining trends over the years.
- Present meaningful HR insights through data visualizations.

## 📂 Dataset Information

| Details | Description |
|---|---|
| Dataset Domain | Human Resources (HR Analytics) |
| Original Records | 3,500 |
| Original Columns | 18 |
| Final Records | 3,465 |
| Final Columns | 21 |
| File Format | CSV / Excel |

The dataset contains employee information, including:

- Employee details
- Age and gender
- Department and job role
- Monthly salary and annual bonus
- Joining date and experience
- Performance rating
- Attendance percentage
- Overtime and training hours
- Job satisfaction
- Employment status
- Education level

The original dataset included real-world data quality issues such as missing values, duplicate records, inconsistent categories, invalid dates, incorrect data types, and unusual numerical values.

## 🛠️ Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Programming and data analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive visualizations |
| Jupyter Notebook | Development environment |

## 🧹 Data Cleaning and Preprocessing

The following data cleaning activities were performed:

- Inspected dataset structure, shape, columns, and data types.
- Identified and handled duplicate records.
- Standardized inconsistent categorical values such as Gender and Department.
- Cleaned salary values by removing currency symbols, commas, and invalid text entries.
- Converted columns into appropriate data types.
- Standardized and converted joining dates into datetime format.
- Identified and investigated unusual numerical values using the IQR method.
- Handled missing values using suitable imputation methods.
- Validated the cleaned dataset to ensure data consistency.

## ⚙️ Feature Engineering

Created three additional columns to support further analysis:

| New Column | Description |
|---|---|
| Joining_Year | Extracted the joining year from Joining_Date |
| Experience_Level | Categorized employees as Fresher, Junior, Mid-Level, and Senior |
| Salary_Range | Grouped employees into Low, Lower-Middle, Upper-Middle, and High salary categories |

## 📈 Exploratory Data Analysis (EDA)

EDA was performed using statistical methods and visualizations to identify patterns and relationships in the HR dataset.

### 1️⃣ Univariate Analysis

Examined individual variables to understand their distributions and characteristics.

- Age distribution
- Monthly salary distribution
- Gender distribution
- Department distribution
- Experience-level distribution

### 2️⃣ Bivariate Analysis

Analysed relationships between two variables.

- Department-wise average salary
- Experience-level-wise average salary
- Department-wise average performance rating
- Attendance vs performance rating
- Department-wise job satisfaction

### 3️⃣ Multivariate Analysis

Examined multiple numerical variables together.

- Experience level vs average age
- Experience level vs average work experience
- Experience level vs average monthly salary

### 4️⃣ Correlation Analysis

Used a correlation matrix to identify the strength and direction of relationships between numerical variables.

Key relationships identified:

- Strong positive correlation between Age and Experience.
- Strong positive correlation between Experience and Monthly Salary.
- Strong positive correlation between Age and Monthly Salary.
- Moderate positive correlation between Monthly Salary and Annual Bonus.

## 📊 Data Visualization

A combination of Matplotlib, Seaborn, and Plotly was used to create the following visualizations.

| No. | Visualization | Chart Type | Library |
|---:|---|---|---|
| 1 | Age Distribution of Employees | Histogram with KDE | Seaborn |
| 2 | Monthly Salary Distribution | Histogram with KDE | Seaborn |
| 3 | Gender Distribution | Count Plot | Seaborn |
| 4 | Department-wise Employee Count | Bar Chart | Matplotlib |
| 5 | Department-wise Average Salary | Bar Chart | Seaborn |
| 6 | Experience Level vs Monthly Salary | Box Plot | Seaborn |
| 7 | Attendance vs Performance Rating | Scatter Plot | Matplotlib |
| 8 | Department-wise Average Job Satisfaction | Bar Chart | Matplotlib |
| 9 | Average Salary by Department and Experience Level | Point Plot | Seaborn |
| 10 | Performance Rating by Department and Experience Level | Heatmap | Matplotlib |
| 11 | Monthly Salary vs Years of Experience | Scatter Plot with Regression Line | Seaborn |
| 12 | Employee Distribution by Employment Status | Pie Chart | Matplotlib |
| 13 | Training Hours Distribution by Department | Violin Plot | Seaborn |
| 14 | Year-wise Employee Joining Trend | Line Chart | Plotly |
| 15 | Monthly Salary Density Distribution | KDE Plot | Plotly |
| 16 | Department-wise Average Salary Distribution | Treemap | Plotly |

## 🔍 Key Findings So Far

- The IT department has the highest employee count and the highest average monthly salary.
- Customer Support has the lowest average monthly salary among departments.
- Senior employees have higher average salaries than employees in other experience levels.
- Average salary generally increases with work experience.
- Attendance percentages are similar across different performance ratings.
- Job satisfaction scores are relatively similar across departments.
- Age and experience have a strong positive correlation.
- Employee joining numbers increased during certain years, with 2020 showing the highest joining count in the analysed data.
- Most employees are active, while resignations account for a larger share of employee exits than terminations.

## 📁 Project Structure

```text
Department-wise-Employee-Performance-and-Salary-Analysis/
│
├── 📂 Dataset/
│   └── Department_Wise_Employee_Performance_and_Salary_Analysis.csv
│
├── 📂 Notebook/
│   └── HR_Employee_Analysis.ipynb
│
├── 📂 Output/
│   └── HR_Employee_Analysis_Cleaned_Data.xlsx
│
└── README.md
```

*Update the file names and folder structure above to match the files you actually upload to GitHub.*

## 🚀 Conclusion

This project demonstrates the use of Python for HR data cleaning, preprocessing, feature engineering, exploratory data analysis, and visualization.

The analysis provides insights into employee demographics, salary distribution, experience, performance, attendance, job satisfaction, and workforce trends.

It also demonstrates how raw and inconsistent HR data can be transformed into meaningful information to support data-driven HR decision-making.

## 👩‍💻 Author

**Aparna P.**

Aspiring Data Analyst | Python | SQL | Power BI | Excel

🔗 [GitHub Profile](https://github.com/)
