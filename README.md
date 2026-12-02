# WEBSITE TRAFFIC ANALYSIS DASHBOARD
## PROJECT REPORT

**Internship Organization:** Syntecxhub  
**Project Title:** Website Traffic Analysis Dashboard  
**Domain:** Data Analytics  
**Tools:** Python, MySQL, Power BI

---

# 1. ABSTRACT

The Website Traffic Analysis Dashboard project focuses on analyzing website visitor data to understand visitor behavior, traffic sources, website engagement, and conversion performance.

The project uses Python for data cleaning and Exploratory Data Analysis (EDA), MySQL for querying and analyzing the dataset, and Power BI for creating an interactive dashboard.

A dataset containing 2,000 website visitor records was analyzed to identify traffic source performance, visitor engagement patterns, bounce rates, and conversion rates.

The analysis provides meaningful insights that can help businesses understand website performance and improve user engagement.

# 2. INTRODUCTION

Website traffic analysis helps businesses understand how visitors interact with their websites.

It provides information about visitor activity, traffic sources, page views, session duration, bounce rates, and conversion rates.

In this project, website traffic data is analyzed using Python, SQL, and Power BI. The analysis identifies important patterns and presents the results through visualizations and a dashboard.

# 3. PROJECT OBJECTIVES

- Analyze website traffic data.
- Identify the most effective traffic sources.
- Understand visitor engagement and browsing behavior.
- Compare new and returning visitors.
- Analyze bounce rate and conversion rate.
- Identify relationships between numerical variables and conversion performance.
- Develop an interactive Power BI dashboard.
- Generate useful business insights and recommendations.

# 4. DATASET DESCRIPTION

The project uses a website traffic dataset containing 2,000 records and 7 original columns.

| Column | Description |
|---|---|
| Page Views | Number of pages viewed by visitors |
| Session Duration | Duration of a visitor's session |
| Bounce Rate | Bounce rate of website sessions |
| Traffic Source | Source of website traffic |
| Time on Page | Time spent on a webpage |
| Previous Visits | Number of previous visits |
| Conversion Rate | Visitor conversion performance |

An additional column, Visitor Type, was created during data preparation.

- Returning Visitor: Previous Visits greater than 0.
- New Visitor: Previous Visits equal to 0.

The final SQL dataset contains 8 columns.

# 5. TOOLS AND TECHNOLOGIES

### Python
Libraries used:
- Pandas
- NumPy
- Matplotlib
- Seaborn

Purpose:
- Dataset loading
- Data cleaning
- Missing-value checking
- Duplicate checking
- Exploratory Data Analysis
- Statistical analysis
- Data visualization

### MySQL

Purpose:
- Importing cleaned data
- Creating database tables
- Data querying
- Aggregate calculations
- GROUP BY and ORDER BY
- Traffic source analysis
- Visitor engagement analysis

### Power BI

Purpose:
- Dashboard development
- KPI presentation
- Traffic source comparison
- Visitor behavior analysis
- Interactive data visualization

# 6. PROJECT METHODOLOGY

### 6.1 Data Collection

The website traffic dataset was loaded into Python using Pandas.

The original dataset contained 2,000 records and 7 columns.

### 6.2 Data Cleaning Using Python

The dataset was examined using:
- head()
- tail()
- info()
- describe()
- isnull().sum()
- duplicated().sum()

The dataset was checked for missing values and duplicate records.

**Cleaning results:**
- Total records: 2,000
- Missing values: 0
- Duplicate records: 0

The cleaned dataset was prepared for further analysis.

### 6.3 Exploratory Data Analysis

Exploratory Data Analysis was performed to understand the distribution and relationships within the dataset.

The following analyses were performed:

- Traffic source distribution
- Page views analysis
- Session duration analysis
- Bounce rate analysis
- Conversion rate analysis
- Visitor engagement analysis
- Correlation analysis

Matplotlib and Seaborn were used to create charts and graphs.

### 6.4 SQL Analysis

The cleaned dataset was imported into MySQL.

SQL queries were performed to answer business questions using aggregate functions, GROUP BY, ORDER BY, and other SQL operations.

The analysis focused on traffic source performance, visitor behavior, conversion performance, and engagement metrics.

### 6.5 Power BI Dashboard Development

The analyzed dataset was used to design a three-page Power BI report.

**Page 1 – Website Traffic Overview**

This page is designed to present:
- Total Records
- Total Page Views
- Average Bounce Rate
- Average Conversion Rate
- Records by Traffic Source
- Visitor Type Distribution
- Average Conversion Rate by Traffic Source
- Average Session Duration by Traffic Source

**Page 2 – Traffic Source Analysis**

This page focuses on:
- Total Records by Traffic Source
- Average Conversion Rate by Traffic Source
- Average Bounce Rate by Traffic Source
- Average Page Views by Traffic Source
- Average Time on Page by Traffic Source
- Average Session Duration by Traffic Source
- Traffic Source Contribution
- Bounce Rate vs Conversion Rate

**Page 3 – Visitor Behaviour Analysis**

This page focuses on:
- Average Page Views by Visitor Type
- Average Session Duration by Visitor Type
- Average Time on Page by Visitor Type
- Average Bounce Rate by Visitor Type
- Average Conversion Rate by Visitor Type
- New vs Returning Visitor Records
- Average Previous Visits by Visitor Type
- Visitor Type Distribution by Traffic Source

# 7. BUSINESS QUESTIONS AND ANALYSIS

### 7.1 Traffic Source Analysis

The following results were obtained from the cleaned dataset.

| Traffic Source | Records | Avg Session Duration | Avg Bounce Rate | Avg Conversion Rate |
|---|---:|---:|---:|---:|
| Direct | 216 | 2.69 | 0.2846 | 0.9787 |
| Organic | 786 | 3.10 | 0.2818 | 0.9823 |
| Paid | 428 | 2.94 | 0.2960 | 0.9790 |
| Referral | 301 | 3.13 | 0.2663 | 0.9877 |
| Social | 269 | 3.06 | 0.2963 | 0.9827 |

**Key Findings:**

- Organic traffic brings the highest number of records (786).
- Referral traffic has the highest average session duration (3.13).
- Referral traffic has the lowest average bounce rate (0.2663).
- Referral traffic has the highest average conversion rate (0.9877).

### 7.2 Visitor Engagement Analysis

Visitors were classified into two categories.

| Visitor Type | Records | Avg Page Views | Avg Session Duration | Avg Conversion Rate |
|---|---:|---:|---:|---:|
| New Visitor | 282 | 4.98 | 3.15 | 0.9675 |
| Returning Visitor | 1718 | 4.95 | 3.00 | 0.9844 |

**Key Findings:**

- Returning visitors represent 1,718 records.
- New visitors represent 282 records.
- New visitors have slightly higher average page views.
- New visitors have slightly higher average session duration.
- Returning visitors have a higher average conversion rate.

### 7.3 Previous Visits Analysis

Previous Visits was analyzed to understand its relationship with conversion performance and engagement.

The results show that visitors with 5 previous visits have an average conversion rate of approximately 0.9949.

Visitors with 7, 8, and 9 previous visits also show high conversion rates, but these groups contain very few records.

### 7.4 Correlation Analysis

Correlation analysis was performed to identify relationships between numerical variables and Conversion Rate.

| Numerical Factor | Correlation with Conversion Rate |
|---|---:|
| Time on Page | 0.2297 |
| Session Duration | 0.1778 |
| Page Views | 0.1266 |
| Previous Visits | 0.1095 |
| Bounce Rate | -0.0491 |

**Key Findings:**

- Time on Page has the strongest positive correlation with Conversion Rate among the analyzed numerical factors.
- Session Duration shows a weak positive relationship.
- Bounce Rate shows a very weak negative relationship.
- These correlations do not establish causation.

# 8. KEY PERFORMANCE INDICATORS

The following KPI values were calculated from the dataset:

| KPI | Result |
|---|---:|
| Total Records | 2,000 |
| Total Page Views | 9,901 |
| Average Page Views | 4.95 |
| Average Session Duration | 3.02 |
| Average Bounce Rate | 0.2848 |
| Average Time on Page | 4.03 |
| Average Conversion Rate | 0.9821 |

# 9. BUSINESS INSIGHTS

1. Organic traffic is the largest traffic source, contributing 786 records.
2. Referral traffic demonstrates the best average conversion and bounce-rate performance.
3. Returning visitors contribute a larger proportion of the dataset.
4. Returning visitors show a higher average conversion rate than new visitors.
5. Time on Page has the strongest positive correlation with Conversion Rate among the numerical factors.
6. Paid and Social traffic have comparatively higher average bounce rates.

# 10. BUSINESS RECOMMENDATIONS

- Improve website content to increase visitor engagement.
- Analyze successful Referral traffic strategies.
- Improve Paid and Social traffic campaigns.
- Encourage new visitors to return to the website.
- Monitor session duration and bounce rates.
- Use the Power BI dashboard to regularly evaluate website performance.
- Continue tracking conversion performance to identify improvement opportunities.

# 11. CONCLUSION

The Website Traffic Analysis Dashboard project demonstrates the practical application of Python, SQL, and Power BI in a complete data analytics workflow.

Python was used for data cleaning and exploratory analysis. MySQL was used to perform business-related queries and extract useful information. Power BI was used to design a three-page dashboard for website traffic overview, traffic source analysis, and visitor behaviour analysis.

The project helped identify the highest-performing traffic sources, compare new and returning visitors, understand engagement metrics, and evaluate conversion performance.

Overall, this project provides practical experience in data analytics, data visualization, SQL querying, and business insight generation.

# 12. SKILLS DEVELOPED

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- NumPy and Pandas
- Matplotlib and Seaborn
- MySQL and SQL Queries
- Power BI Dashboard Development
- Data Visualization
- Business Intelligence
- Analytical and Problem-Solving Skills

---

**PROJECT DETAILS**

**Project Name:** Website Traffic Analysis Dashboard

**Internship Organization:** Syntecxhub

**Technologies Used:** Python | MySQL | Power BI

**Project Status:** Analysis and dashboard development

**Prepared By:** [Mari Muthu M]
