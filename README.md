# 📊 Department-wise Employee Performance and Salary Analysis

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

## 📌 Project Overview

This project focuses on analysing employee data to understand workforce distribution, salary patterns, employee performance, job satisfaction, attendance, and training activities across different departments.

Using Python, the project transforms raw and inconsistent HR data into a structured dataset and explores meaningful patterns through statistical analysis and visualizations.

## 🎯 Project Objectives

- Analyse employee distribution across departments and gender.
- Compare salaries across departments and experience levels.
- Understand the relationship between experience and salary.
- Examine employee performance and job satisfaction.
- Analyse attendance and training patterns.
- Explore employee joining trends over the years.
- Identify meaningful HR insights to support better decision-making.

## 📂 Dataset Details

| Description | Details |
|---|---|
| Domain | Human Resources (HR Analytics) |
| Original Records | 3,500 |
| Original Columns | 18 |
| Final Records | 3,465 |
| Final Columns | 21 |
| Format | CSV / Excel |

**Dataset includes:**
- Employee ID, Name, Age and Gender
- Department and Job Role
- Monthly Salary and Annual Bonus
- Joining Date and Experience
- Performance Rating and Attendance
- Training Hours and Job Satisfaction
- Employment Status and Education Level

## 🛠️ Tools and Technologies

| Technology | Usage |
|---|---|
| Python | Programming and analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualizations |
| Plotly | Interactive visualizations |
| Jupyter Notebook | Project development |

## 🧹 Data Cleaning and Preprocessing

The original dataset contained real-world data quality issues. The following steps were performed:

- 🔍 Inspected dataset structure, columns, data types and summary statistics.
- 🧹 Identified and handled duplicate records.
- 🔄 Standardized inconsistent categorical values.
- 💰 Cleaned salary values and converted them into numerical format.
- 📅 Standardized joining dates and handled invalid date entries.
- 🔢 Converted columns into appropriate data types.
- 📊 Identified and investigated unusual numerical values using the IQR method.
- 🩹 Handled missing values using suitable imputation methods.
- ✅ Validated the cleaned dataset.

## ⚙️ Feature Engineering

Created three new columns to support further analysis:

| New Feature | Description |
|---|---|
| `Joining_Year` | Extracted the year from the employee joining date |
| `Experience_Level` | Categorized employees as Fresher, Junior, Mid-Level and Senior |
| `Salary_Range` | Grouped employees into Low, Lower-Middle, Upper-Middle and High salary ranges |

## 📈 Exploratory Data Analysis (EDA)

Performed different types of analysis to understand employee data and identify meaningful patterns.

**1. Univariate Analysis**
- Age and monthly salary distribution
- Gender and department distribution
- Experience-level distribution

**2. Bivariate Analysis**
- Department-wise average salary
- Experience-level-wise average salary
- Department-wise performance rating
- Attendance vs performance rating
- Department-wise job satisfaction

**3. Multivariate Analysis**
- Experience level, age and average salary
- Department and experience-level comparisons

**4. Correlation Analysis**
- Examined relationships between numerical variables.
- Identified strong positive relationships between age, experience and monthly salary.

## 📊 Data Visualizations 

Created 14 visualizations using Matplotlib, Seaborn, and Plotly to explore employee data and identify meaningful patterns.

| No. | Visualization | Chart Type | Library |
|---:|---|---|---|
| 1 | Age Distribution of Employees | Histogram | Seaborn |
| 2 | Monthly Salary Distribution | Histogram | Seaborn |
| 3 | Gender Distribution | Count Plot | Seaborn |
| 4 | Department-wise Employee Count | Bar Chart | Matplotlib |
| 5 | Department-wise Average Salary | Bar Chart | Seaborn |
| 6 | Experience Level vs Monthly Salary | Box Plot | Seaborn |
| 7 | Attendance vs Performance Rating | Scatter Plot | Matplotlib |
| 8 | Department-wise Average Job Satisfaction | Bar Chart | Matplotlib |
| 9 | Average Salary by Department and Experience Level | Point Plot | Seaborn |
| 10 | Performance Rating by Department and Experience Level | Heatmap | Matplotlib |
| 11 | Monthly Salary vs Years of Experience | Scatter Plot | Seaborn |
| 12 | Employee Distribution by Employment Status | Pie Chart | Matplotlib |
| 13 | Training Hours Distribution by Department | Violin Plot | Seaborn |
| 14 | Year-wise Employee Joining Trend | Line Chart | Plotly |

## 💡 Key Findings

- 🏢 IT has the highest employee count, while Procurement has the lowest.
- 💰 IT has the highest average monthly salary, whereas Customer Support has the lowest.
- 📈 Senior employees have higher average salaries than employees in other experience levels.
- ⭐ Average performance ratings are relatively similar across departments.
- 📅 Attendance percentages are very similar across different performance ratings.
- 😊 IT has the highest average job satisfaction score, while Marketing has the lowest.
- 🎓 Training hours vary across employees and departments.
- 👥 Most employees are active in the organization.
- 🔗 Age and experience have a very strong positive correlation, while experience and salary also have a strong positive relationship.

## 📋 Recommendations

Based on the findings and insights, the following recommendations are suggested:

- Improve workforce planning and employee allocation across departments.
- Review salary and compensation structures.
- Provide career development and training opportunities.
- Identify factors influencing employee performance.
- Improve employee satisfaction and engagement.
- Analyse reasons for employee resignations and strengthen retention strategies.
- Use historical joining trends to support recruitment planning.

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

## 🏁 Conclusion

This project helped analyse employee data and understand important aspects such as salary, experience, performance, attendance and job satisfaction.

Using Python, the raw dataset was cleaned, processed and analysed to identify useful patterns and trends.

The findings and recommendations highlight areas where HR can improve employee management, workforce planning and employee satisfaction.

Overall, this project provided practical experience in using Python for data analysis and understanding how data can support better decision-making.

---

## 👩‍💻 About Me

**Aparna P.**

Aspiring Data Analyst | Python | SQL | Power BI | Excel

I am interested in exploring data, identifying meaningful insights and using analytical skills to solve real-world business problems.

🔗 **GitHub:** [Visit My GitHub Profile](https://github.com/)

---

⭐ *If you find this project useful, feel free to explore the notebook and share your feedback.*
