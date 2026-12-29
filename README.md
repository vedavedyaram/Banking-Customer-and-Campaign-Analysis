
# 🏦 Banking Customer & Campaign Analysis

### 📊 End-to-End Data Analytics Project | Python | Power BI | Business Intelligence

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Data_Analysis-Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Numerical_Computing-NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Visualization-Matplotlib-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Visualization-Seaborn-4C72B0?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Business_Intelligence-Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Analytics-DAX-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Environment-Jupyter-orange?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/Project-Completed-brightgreen?style=for-the-badge" />
</p>

---

# 📌 1. PROJECT OVERVIEW

**Banking Customer & Campaign Analysis** is an end-to-end data analytics project focused on understanding banking customer behaviour, analysing financial characteristics, and evaluating marketing campaign performance.

Banks regularly conduct marketing campaigns to promote financial products such as term deposits. However, not every customer responds positively to these campaigns. Understanding customer demographics, financial backgrounds, previous campaign interactions, and subscription patterns can help banks improve customer engagement and marketing strategies.

The main objective of this project is to transform raw banking customer data into meaningful business insights using Python and Microsoft Power BI.

Python was used for data cleaning, preprocessing, and Exploratory Data Analysis (EDA). Power BI was used to develop four interactive dashboards that provide insights into customer demographics, financial information, subscription behaviour, and campaign performance.

The project provides a structured analytical view of banking customers and marketing activities to support data-driven business decisions.

### ✨ PROJECT HIGHLIGHTS

- 📊 Analysed **45,211 banking customer records**.
- 🐍 Performed data cleaning and preprocessing using Python.
- 🔍 Conducted Exploratory Data Analysis (EDA).
- 👥 Analysed customer demographics and behaviour.
- 💰 Examined financial information and loan characteristics.
- 📞 Evaluated marketing campaign activities.
- 📈 Developed **4 interactive Power BI dashboards**.
- 🧮 Created DAX measures for KPI calculations.
- 💡 Generated business insights and recommendations.

---

# 🎯 2. PROJECT OBJECTIVES

The primary objectives of this project are:

- 👥 Analyse customer demographics, including age, occupation, marital status, and education.
- 💰 Understand customer financial information, including account balance and loan details.
- 📊 Identify customers who subscribed and those who did not subscribe to term deposits.
- 📞 Analyse customer responses to marketing campaigns.
- 📈 Evaluate campaign contacts and previous campaign outcomes.
- 📱 Understand different communication methods used during campaigns.
- 🔍 Identify customer segments with different subscription patterns.
- 📊 Develop interactive Power BI dashboards.
- 💡 Generate insights to support better marketing strategies and business decisions.

---

# 📂 3. DATASET INFORMATION

**Dataset Name:** Bank Marketing Dataset

**Dataset File:** `bank-full.csv`

**Domain:** Banking and Financial Services

**Dataset Size:** 45,211 Rows × 17 Columns

**Target Variable:** `y`

The dataset contains customer information from a Portuguese banking institution and records related to its direct marketing campaigns.

It includes demographic details, financial information, customer contact history, campaign interactions, and term deposit subscription outcomes.

### 📋 DATASET ATTRIBUTES

| Column | Description |
|---|---|
| age | Age of the customer |
| job | Customer occupation |
| marital | Marital status |
| education | Education qualification |
| default | Credit default status |
| balance | Average yearly account balance |
| housing | Housing loan status |
| loan | Personal loan status |
| contact | Communication method |
| day | Last contact day of the month |
| month | Last contact month |
| duration | Last contact duration in seconds |
| campaign | Number of contacts during the current campaign |
| pdays | Days since the customer was previously contacted |
| previous | Number of contacts before the current campaign |
| poutcome | Previous marketing campaign outcome |
| y | Term deposit subscription status |

### 🎯 TARGET VARIABLE

The target column is `y`.

- **Yes:** Customer subscribed to a term deposit.
- **No:** Customer did not subscribe to a term deposit.

---

# 🛠️ 4. TECHNOLOGIES & TOOLS USED

| Technology | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Microsoft Power BI | Interactive dashboard development |
| DAX | KPI calculations and measures |
| Jupyter Notebook | Python development environment |

### 💻 TECHNICAL SKILLS APPLIED

- 🐍 Python Programming
- 🧹 Data Cleaning and Preprocessing
- 🔍 Exploratory Data Analysis
- 📊 Data Visualization
- 📈 Business Intelligence
- 🧮 DAX Measures
- 📋 KPI Development
- 💡 Business Insights

---

# 🧹 5. DATA CLEANING & PREPROCESSING

Data cleaning and preprocessing were performed using Python before developing the dashboards.

### DATA PREPARATION STEPS

1. Imported the dataset using Pandas.
2. Inspected dataset structure, rows, columns, and data types.
3. Checked missing and unknown values.
4. Identified duplicate records.
5. Replaced unknown categorical values with `Not Specified`.
6. Reviewed numerical and categorical columns.
7. Examined customer and campaign variables.
8. Prepared the processed dataset for exploratory analysis.
9. Used the prepared data for Power BI dashboard development.

### IMPORTANT DATASET CONSIDERATIONS

- `pdays = -1` indicates that the customer was not previously contacted.
- `duration` represents the last contact duration in seconds.
- `campaign` represents the number of contacts during the current campaign.
- `previous` represents the number of contacts before the current campaign.

**Note:** The duration variable is only known after a call. It should not be used for a prediction made before contacting the customer.

---

# 🔍 6. EXPLORATORY DATA ANALYSIS (EDA)

Exploratory Data Analysis was performed to understand the dataset and identify meaningful patterns.

### 👥 CUSTOMER DEMOGRAPHICS
- Age distribution.
- Occupation analysis.
- Marital status.
- Education levels.

### 💰 FINANCIAL ANALYSIS
- Account balance distribution.
- Housing loan status.
- Personal loan status.
- Credit default information.

### 📊 SUBSCRIPTION ANALYSIS
- Subscribed customers.
- Non-subscribed customers.
- Subscription distribution.
- Customer subscription patterns.

### 📞 CAMPAIGN ANALYSIS
- Current campaign contacts.
- Previous campaign contacts.
- Monthly campaign activity.
- Contact methods.
- Previous campaign outcomes.

EDA provided the foundation for creating the four Power BI dashboards.

---

# 📊 7. POWER BI DASHBOARD DEVELOPMENT

The project contains **four interactive Power BI dashboards**, each designed to analyse a different aspect of banking customers and marketing campaign performance.

Each dashboard includes relevant KPIs, visualizations, and analytical information to help understand the dataset from different business perspectives.

---

# 📈 DASHBOARD 1: BANKING OVERVIEW

## 🎯 DASHBOARD PURPOSE

The Banking Overview dashboard provides a high-level summary of the banking customer dataset.

It focuses on total customers, subscription performance, customer age distribution, occupation categories, and monthly subscription trends.

This dashboard acts as the starting point for understanding the overall customer base and subscription distribution.

### 📌 KEY PERFORMANCE INDICATORS (KPIs)

**1. Total Customers**

Displays the total number of customer records available in the dataset.

**2. Total Subscriptions**

Displays the number of customers who subscribed to a term deposit.

**3. Non-Subscriptions**

Displays the number of customers who did not subscribe to a term deposit.

**4. Average Customer Age**

Displays the average age of customers in the dataset.

### 📊 DASHBOARD VISUALIZATIONS

**1. Age Distribution**

Shows how customers are distributed across different age groups.

It helps identify the age groups that are more represented in the customer dataset.

**2. Subscription Distribution**

Compares subscribed and non-subscribed customers.

It provides an overview of the overall term deposit subscription distribution.

**3. Occupation Analysis**

Displays customer distribution across different occupational categories.

It helps understand the professional background of the banking customer base.

**4. Monthly Subscription Trends**

Shows subscription activity across different months.

It helps compare subscription records across campaign months.

### 💡 BUSINESS INSIGHTS

- Provides an overall understanding of the customer base.
- Highlights the distribution of subscription outcomes.
- Helps identify customer age groups and occupations for further analysis.
- Shows how subscription activity varies across months.
- Provides a summary of important banking KPIs.

### 🏢 BUSINESS VALUE

This dashboard helps management understand the overall customer population and subscription performance. It provides a quick overview of important business metrics and identifies areas that require further analysis.

---

# 👥 DASHBOARD 2: CUSTOMER DEMOGRAPHICS

## 🎯 DASHBOARD PURPOSE

The Customer Demographics dashboard focuses on understanding the demographic characteristics of banking customers.

It analyses age groups, marital status, occupation, and education levels to understand different customer segments.

### 📌 KEY PERFORMANCE INDICATORS (KPIs)

**1. Total Customers**

Displays the total number of customers included in the analysis.

**2. Average Age**

Shows the average age of the customer population.

**3. Married Customers**

Displays the number of customers whose marital status is recorded as married.

**4. Single Customers**

Displays the number of customers whose marital status is recorded as single.

### 📊 DASHBOARD VISUALIZATIONS

**1. Age Group Analysis**

Categorizes customers into different age groups.

It helps understand the distribution of customers across age categories.

**2. Marital Status Distribution**

Displays the distribution of customers based on marital status, including married, single, and divorced.

**3. Occupation Distribution**

Shows the distribution of customers across different occupations.

It helps identify the major professional categories in the dataset.

**4. Education Analysis**

Displays customer distribution based on education qualifications.

It provides an overview of the education background of the customer base.

### 💡 BUSINESS INSIGHTS

- Helps understand the demographic structure of customers.
- Identifies the most represented age groups.
- Shows the distribution of customers across marital statuses.
- Provides insights into occupational categories.
- Helps understand the education background of customers.

### 🏢 BUSINESS VALUE

This dashboard supports customer segmentation by providing demographic information. It helps marketing teams understand the composition of the customer base and plan campaigns for different customer groups.

---

# 💰 DASHBOARD 3: FINANCIAL ANALYSIS

## 🎯 DASHBOARD PURPOSE

The Financial Analysis dashboard focuses on understanding customer financial characteristics.

It analyses account balances, housing loans, personal loans, and credit default information.

### 📌 KEY PERFORMANCE INDICATORS (KPIs)

**1. Total Customers**

Displays the total number of customers included in the financial analysis.

**2. Average Account Balance**

Displays the average yearly account balance across customers.

**3. Housing Loan Customers**

Displays the number of customers who have housing loans.

**4. Personal Loan Customers**

Displays the number of customers who have personal loans.

### 📊 DASHBOARD VISUALIZATIONS

**1. Account Balance Distribution**

Shows the distribution of customer account balances.

It helps understand how account balances vary across customers.

**2. Housing Loan Analysis**

Compares customers with and without housing loans.

It helps identify the distribution of housing loan customers.

**3. Credit Default Analysis**

Displays the distribution of customers based on their credit default status.

It provides an overview of the recorded credit default information.

**4. Personal Loan Analysis**

Compares customers with and without personal loans.

It provides an overview of personal loan distribution.

### 💡 BUSINESS INSIGHTS

- Provides an overview of customer financial profiles.
- Identifies the distribution of housing loan customers.
- Analyses personal loan patterns.
- Shows customer credit default information.
- Supports financial customer segmentation.

### 🏢 BUSINESS VALUE

This dashboard helps understand customer financial characteristics and loan-related information. These insights can support financial profile analysis and customer segmentation.

---

# 📞 DASHBOARD 4: CAMPAIGN PERFORMANCE

## 🎯 DASHBOARD PURPOSE

The Campaign Performance dashboard focuses on evaluating marketing campaign activity and customer interactions.

It analyses current campaign contacts, previous campaign interactions, contact methods, and previous campaign outcomes.

### 📌 KEY PERFORMANCE INDICATORS (KPIs)

**1. Total Campaign Contacts**

Displays the total number of contacts recorded during the current marketing campaign.

**2. Average Campaign Contacts**

Displays the average number of times customers were contacted during the current campaign.

**3. Successful Previous Campaigns**

Displays the number of customer records with a successful previous campaign outcome.

**4. Previous Campaign Contacts**

Displays the total number of contacts recorded before the current campaign.

### 📊 DASHBOARD VISUALIZATIONS

**1. Current Campaign Contact Analysis**

Displays the number of contacts made to customers during the current campaign.

It helps understand how frequently customers were contacted.

**2. Monthly Campaign Analysis**

Shows campaign activity across different months.

It helps compare the distribution of campaign activity.

**3. Contact Method Analysis**

Displays campaign information based on different communication methods.

It helps compare customer interactions across contact channels.

**4. Previous Campaign Outcome Analysis**

Shows the distribution of previous campaign outcomes, including success, failure, and other recorded outcomes.

It helps understand historical campaign results.

### 💡 BUSINESS INSIGHTS

- Helps evaluate the level of marketing activity.
- Shows how frequently customers were contacted.
- Provides insights into previous campaign outcomes.
- Helps compare different communication methods.
- Supports the evaluation of future marketing strategies.

### 🏢 BUSINESS VALUE

This dashboard helps marketing teams understand campaign activity, customer interactions, and historical campaign outcomes. It provides useful information for reviewing and planning future marketing campaigns.

---

# 📈 8. KEY PROJECT FINDINGS

The analysis was performed on **45,211 customer records**.

| Metric | Result |
|---|---:|
| Total Customers | 45,211 |
| Total Subscriptions | 5,289 |
| Non-Subscriptions | 39,922 |
| Subscription Rate | 11.70% |
| Average Customer Age | 40.94 Years |

### 📊 SUBSCRIPTION ANALYSIS

- 5,289 customer records were marked as subscribed.
- 39,922 customer records were marked as not subscribed.
- The overall subscription rate was approximately 11.70%.
- Most customer records were associated with non-subscription outcomes.

### 👥 CUSTOMER ANALYSIS

- Demographic analysis provides an overview of age, occupation, education, and marital status.
- Financial analysis provides an understanding of account balances and loan-related characteristics.
- Customer segmentation helps organize the customer base into meaningful groups.

### 📞 CAMPAIGN ANALYSIS

- Current campaign contacts help measure marketing activity.
- Previous campaign contacts provide information about historical customer interactions.
- Previous campaign outcomes help understand recorded campaign results.
- Contact method analysis provides a comparison of communication channels.

---

# 🧮 9. DAX MEASURES USED IN POWER BI

DAX (Data Analysis Expressions) was used to calculate important business KPIs and analytical measures.

### 1. TOTAL CUSTOMERS

```dax
Total Customers =
COUNTROWS('bank_cleaned')
```

### 2. TOTAL SUBSCRIPTIONS

```dax
Total Subscriptions =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[y] = "yes"
)
```

### 3. NON-SUBSCRIPTIONS

```dax
Non Subscriptions =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[y] = "no"
)
```

### 4. SUBSCRIPTION RATE

```dax
Subscription Rate =
DIVIDE(
    [Total Subscriptions],
    [Total Customers],
    0
)
```

### 5. AVERAGE CUSTOMER AGE

```dax
Average Customer Age =
AVERAGE('bank_cleaned'[age])
```

### 6. AVERAGE ACCOUNT BALANCE

```dax
Average Account Balance =
AVERAGE('bank_cleaned'[balance])
```

### 7. MARRIED CUSTOMERS

```dax
Married Customers =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[marital] = "married"
)
```

### 8. SINGLE CUSTOMERS

```dax
Single Customers =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[marital] = "single"
)
```

### 9. HOUSING LOAN CUSTOMERS

```dax
Housing Loan Customers =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[housing] = "yes"
)
```

### 10. PERSONAL LOAN CUSTOMERS

```dax
Personal Loan Customers =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[loan] = "yes"
)
```

### 11. TOTAL CAMPAIGN CONTACTS

```dax
Total Campaign Contacts =
SUM('bank_cleaned'[campaign])
```

### 12. AVERAGE CAMPAIGN CONTACTS

```dax
Average Campaign Contacts =
AVERAGE('bank_cleaned'[campaign])
```

### 13. SUCCESSFUL PREVIOUS CAMPAIGNS

```dax
Successful Previous Campaigns =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[poutcome] = "success"
)
```

### 14. PREVIOUS CAMPAIGN CONTACTS

```dax
Previous Campaign Contacts =
SUM('bank_cleaned'[previous])
```

**Note:** These are DAX measures that respond dynamically to relevant report filters and slicers. The successful previous campaigns measure counts customer records with a successful previous outcome, not distinct campaign events.

---

# 💡 10. BUSINESS INSIGHTS & RECOMMENDATIONS

Based on the analytical areas covered in this project, the following recommendations can support better marketing planning.

### 1. 👥 CUSTOMER SEGMENTATION

Banks can group customers based on demographic and financial characteristics to understand different customer segments.

### 2. 🎯 TARGETED MARKETING

Marketing teams can use customer analysis to plan relevant campaigns for different customer groups.

### 3. 📞 CAMPAIGN OPTIMIZATION

Campaign contact frequency can be reviewed to understand how frequently customers are contacted and evaluate campaign efficiency.

### 4. 📱 CONTACT METHOD EVALUATION

Different communication methods can be compared using campaign outcome information.

### 5. 📊 HISTORICAL CAMPAIGN ANALYSIS

Previous campaign outcomes can be analysed to understand historical customer responses and improve future planning.

### 6. 💡 DATA-DRIVEN DECISIONS

Interactive Power BI dashboards allow business users to explore customer and campaign information through filters and visualizations.

These recommendations are based on observed data patterns and do not establish causal relationships.

---

# ⚠️ 11. PROJECT LIMITATIONS

- The analysis is based on historical banking customer and campaign records.
- The dataset represents a particular banking institution and marketing context.
- Observed patterns do not establish cause-and-effect relationships.
- The duration variable is known only after a call and should not be used for pre-contact prediction.
- Historical campaign outcomes do not guarantee future campaign performance.
- Demographic and financial characteristics alone cannot fully explain subscription decisions.

---

# 📁 12. PROJECT FOLDER STRUCTURE

```text
Banking-Customer-and-Campaign-Analysis/
│
├── Dataset/
│   └── bank-full.csv
│
├── Notebook/
│   └── Banking Customer & Campaign Analysis.ipynb
│
├── Dashboard/
│   └── Banking Customer & Campaign Analysis.pbix
│
├── Screenshots/
│   ├── Banking_Overview.png
│   ├── Customer_Demographics.png
│   ├── Financial_Analysis.png
│   └── Campaign_Performance.png
│
└── README.md
```

---

# 🚀 13. PROJECT OUTCOME

This project demonstrates the complete data analytics workflow, starting from raw data inspection and data cleaning to Exploratory Data Analysis, KPI development, and interactive dashboard creation.

By combining Python and Power BI, the project transforms raw banking data into meaningful business insights.

The four dashboards provide different analytical perspectives:

- 📊 **Banking Overview:** Understands the overall customer base and subscription distribution.
- 👥 **Customer Demographics:** Analyses the demographic characteristics of customers.
- 💰 **Financial Analysis:** Examines customer financial and loan-related information.
- 📞 **Campaign Performance:** Evaluates marketing activity and previous campaign outcomes.

The project demonstrates practical knowledge of data analytics, business intelligence, data visualization, and analytical reporting.

---

# 📚 14. SKILLS DEMONSTRATED

- 🐍 Python Programming
- 🧹 Data Cleaning and Preprocessing
- 🔍 Exploratory Data Analysis (EDA)
- 🐼 Pandas
- 🔢 NumPy
- 📊 Matplotlib and Seaborn
- 📈 Microsoft Power BI
- 🧮 DAX Measures
- 📌 KPI Development
- 📊 Data Visualization
- 💡 Business Intelligence
- 📋 Analytical Reporting
- 🎯 Data-Driven Decision Making

---

# 👨‍💻 15. ABOUT THE AUTHOR

### Vedavedyaram Mundru

**Aspiring Data Analyst | Python | SQL | Power BI | Data Analytics**

Passionate about analysing data, developing interactive dashboards, discovering meaningful insights, and solving business problems through data-driven approaches.

### 📬 CONNECT WITH ME

<p align="left">
  <a href="mailto:mundruvedavedyaram@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/mvvram">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/vedavedyaram">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

📧 **Email:** mundruvedavedyaram@gmail.com

💼 **LinkedIn:** [Connect with me](https://www.linkedin.com/in/mvvram)

💻 **GitHub:** [Explore my repositories](https://github.com/vedavedyaram)

---

# ⭐ THANK YOU FOR VISITING MY PROJECT!

If you find this project useful or informative, please consider giving this repository a ⭐ star.

**Thank you for exploring my Banking Customer & Campaign Analysis project!**
