
# 🏦 BANKING CUSTOMER & CAMPAIGN ANALYSIS

### An End-to-End Data Analytics & Business Intelligence Project Using Python and Power BI

---

## 📌 1. Project Overview

Banking Customer & Campaign Analysis is an end-to-end data analytics project designed to understand banking customer behaviour, analyse financial characteristics, and evaluate the effectiveness of marketing campaigns.

Banks regularly conduct marketing campaigns to promote financial products such as term deposits. However, not every customer responds positively to these campaigns. Understanding customer demographics, financial backgrounds, previous interactions, and subscription patterns is important for improving customer engagement and marketing strategies.

The main purpose of this project is to transform raw banking customer data into meaningful business insights through data analysis and interactive visualization.

This project uses Python for data cleaning, preprocessing, and Exploratory Data Analysis (EDA). Microsoft Power BI is used to develop four interactive dashboards that provide a detailed view of customer demographics, financial information, subscription behaviour, and campaign performance.

The dashboards help understand customer characteristics, identify subscription patterns, analyse marketing interactions, and support data-driven business decisions.

### Project Highlights

- Analysed 45,211 banking customer records.
- Performed data cleaning and preprocessing using Python.
- Conducted Exploratory Data Analysis (EDA).
- Analysed customer demographic and financial information.
- Evaluated current and previous marketing campaigns.
- Developed four interactive Power BI dashboards.
- Created KPI measures using DAX.
- Identified important customer subscription patterns.
- Generated business insights and recommendations.

---

## 🎯 2. Project Objectives

The primary objectives of this project are:

1. **Customer Behaviour Analysis:** Understand customer characteristics and identify different customer segments.

2. **Demographic Analysis:** Analyse customer age, occupation, marital status, and education.

3. **Financial Analysis:** Understand account balances, housing loans, personal loans, and credit default information.

4. **Subscription Analysis:** Identify customers who subscribed and those who did not subscribe to term deposits.

5. **Campaign Performance Analysis:** Evaluate the performance of marketing campaigns and customer interactions.

6. **Contact Method Analysis:** Understand how different communication methods are represented in campaign outcomes.

7. **Historical Campaign Analysis:** Analyse previous campaign contacts and their outcomes.

8. **Business Intelligence:** Build interactive dashboards that help users explore banking data and make informed decisions.

---

## 📊 3. Dataset Description

**Dataset Name:** Bank Marketing Dataset

**Dataset File:** bank-full.csv

**Domain:** Banking and Financial Services

**Dataset Size:** 45,211 Rows × 17 Columns

**Target Variable:** y

The dataset contains customer information collected from a Portuguese banking institution and records related to its direct marketing campaigns.

The dataset helps analyse customer demographics, financial characteristics, marketing interactions, and term deposit subscription decisions.

### Dataset Attributes

| Column | Description |
|---|---|
| age | Age of the customer |
| job | Occupation of the customer |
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
| y | Whether the customer subscribed to a term deposit |

### Target Variable Explanation

The target column `y` represents the customer's subscription decision.

- **Yes:** Customer subscribed to a term deposit.
- **No:** Customer did not subscribe to a term deposit.

This variable is used to understand subscription patterns throughout the project.

---

## 🛠️ 4. Technologies and Tools Used

| Technology | Application in the Project |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations and calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Microsoft Power BI | Interactive dashboard development |
| DAX | KPI calculations and analytical measures |
| Jupyter Notebook | Python development environment |

### Technology Overview

**Python:** Used to process and analyse the banking dataset.

**Pandas:** Used for reading, inspecting, cleaning, and manipulating customer records.

**NumPy:** Used for numerical operations and calculations.

**Matplotlib and Seaborn:** Used to explore customer distributions and relationships through charts.

**Power BI:** Used to create four interactive dashboards that present the analysis in a business-friendly format.

**DAX:** Used to calculate important KPIs and dynamic measures for dashboard reporting.

---

## 🧹 5. Data Cleaning and Preprocessing

Data cleaning is an important step in preparing raw data for analysis.

Before developing the dashboards, the dataset was examined and prepared using Python.

### Data Preparation Activities

**1. Dataset Import**

Imported the Bank Marketing dataset into Python using Pandas.

**2. Data Inspection**

Checked the dataset structure, number of rows, columns, data types, and sample records.

**3. Missing and Unknown Value Analysis**

Inspected missing values and categorical columns containing unknown entries.

**4. Handling Unknown Values**

Replaced unknown categorical values with `Not Specified` to make the categories easier to understand in reports.

**5. Duplicate Analysis**

Checked for duplicate records as part of the data quality process.

**6. Data Type Validation**

Reviewed the data types of numerical and categorical variables.

**7. Numerical Data Analysis**

Examined age, balance, campaign, duration, previous contacts, and other numerical columns.

**8. Categorical Data Analysis**

Analysed occupation, marital status, education, contact type, loan status, and campaign outcomes.

**9. Final Data Preparation**

Prepared the processed dataset for Exploratory Data Analysis and Power BI dashboard development.

### Important Dataset Considerations

- `pdays = -1` indicates that the customer was not previously contacted.
- `duration` represents the duration of the last contact in seconds.
- The `campaign` column represents the number of contacts during the current campaign.
- The `previous` column represents the number of contacts before the current campaign.

The duration column is only known after a call and should not be used for a prediction made before contacting the customer.

---

## 🔍 6. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand customer behaviour and discover patterns within the banking dataset.

### Areas Covered in EDA

**Customer Demographics**
- Age distribution.
- Occupation distribution.
- Marital status.
- Education levels.

**Financial Information**
- Account balance distribution.
- Housing loan status.
- Personal loan status.
- Credit default status.

**Subscription Analysis**
- Subscribed customers.
- Non-subscribed customers.
- Subscription percentage.
- Customer subscription patterns.

**Campaign Analysis**
- Current campaign contacts.
- Previous campaign contacts.
- Monthly campaign activity.
- Contact methods.
- Previous campaign outcomes.

EDA helped identify relevant customer and campaign characteristics and supported the design of the four Power BI dashboards.

---

# 📊 7. POWER BI DASHBOARD DEVELOPMENT

The project includes four interactive Power BI dashboards.

Each dashboard has a specific analytical purpose and presents customer information through KPI cards, charts, and visual representations.

The four dashboards are designed to provide a complete view of the banking customer base and marketing campaign activities.

---

# 📈 DASHBOARD 1: BANKING OVERVIEW

## 1. Dashboard Purpose

The Banking Overview dashboard provides a high-level summary of the entire banking customer dataset.

It helps understand the total customer base, subscription performance, customer age distribution, occupation categories, and monthly subscription trends.

This dashboard acts as the starting point for analysing the overall performance of the banking marketing campaign.

### Key Performance Indicators (KPIs)

**1. Total Customers**

Displays the total number of customer records available in the dataset.

It represents the overall customer population included in the analysis.

**2. Total Subscriptions**

Displays the number of customers who subscribed to a term deposit.

This KPI helps measure the number of successful subscription records.

**3. Non-Subscriptions**

Displays the number of customers who did not subscribe to a term deposit.

It helps understand the proportion of customers who did not respond positively to the campaign.

**4. Average Customer Age**

Displays the average age of customers in the dataset.

It provides a general understanding of the age profile of the banking customer base.

### Dashboard Visualizations

**1. Age Distribution**

This visualization represents the distribution of customers across different age groups.

It helps identify the age groups that are more represented in the dataset.

**2. Subscription Distribution**

This chart compares subscribed and non-subscribed customers.

It provides an overview of the overall term deposit subscription distribution.

**3. Occupation Analysis**

This visualization displays customers across different occupational categories.

It helps understand the professional background of the customer base.

**4. Monthly Subscription Trends**

This visualization represents subscription activity across different months.

It helps compare the number of subscriptions recorded during different campaign months.

### Business Value

The Banking Overview dashboard helps management understand the overall customer base and subscription performance.

It provides a quick summary of important business KPIs and helps identify areas that require further analysis.

---

# 👥 DASHBOARD 2: CUSTOMER DEMOGRAPHICS

## 2. Dashboard Purpose

The Customer Demographics dashboard focuses on understanding the demographic characteristics of banking customers.

Customer demographics are important because they provide information about the composition of the customer base.

This dashboard analyses age groups, marital status, occupation, and education levels to understand different customer segments.

### Key Performance Indicators (KPIs)

**1. Total Customers**

Displays the total number of customers included in the analysis.

**2. Average Age**

Shows the average age of the customer population.

It provides an overview of the age profile of customers.

**3. Married Customers**

Displays the number of customers whose marital status is recorded as married.

**4. Single Customers**

Displays the number of customers whose marital status is recorded as single.

### Dashboard Visualizations

**1. Age Group Analysis**

Customers are categorized into different age groups.

This visualization helps understand the distribution of customers across age categories.

It also helps identify the most represented customer age groups.

**2. Marital Status Distribution**

Displays customers based on their marital status.

The categories include married, single, and divorced.

It helps understand the marital composition of the banking customer base.

**3. Occupation Distribution**

Shows the distribution of customers across different occupations.

It helps identify the major professional categories represented in the dataset.

**4. Education Analysis**

Displays customer distribution according to education qualifications.

It provides an overview of the education background of customers.

### Business Value

The Customer Demographics dashboard helps understand the characteristics of different customer groups.

It supports customer segmentation and provides useful demographic information for planning targeted marketing strategies.

---

# 💰 DASHBOARD 3: FINANCIAL ANALYSIS

## 3. Dashboard Purpose

The Financial Analysis dashboard focuses on understanding customer financial characteristics.

It provides an overview of account balances, housing loans, personal loans, and credit default information.

Financial analysis helps understand the banking and loan-related profile of customers.

### Key Performance Indicators (KPIs)

**1. Total Customers**

Displays the total number of customers included in the financial analysis.

**2. Average Account Balance**

Displays the average yearly account balance across customers.

It provides an overall understanding of the account balance profile.

**3. Housing Loan Customers**

Displays the number of customers who have housing loans.

It helps understand the distribution of housing loan customers.

**4. Personal Loan Customers**

Displays the number of customers who have personal loans.

It provides an overview of personal loan activity within the customer base.

### Dashboard Visualizations

**1. Account Balance Distribution**

This visualization shows the distribution of customer account balances.

It helps understand how account balances vary across the banking customer base.

**2. Housing Loan Analysis**

Displays the distribution of customers with and without housing loans.

It helps identify the proportion of customers who have housing loan commitments.

**3. Credit Default Analysis**

Displays the credit default status of customers.

It helps understand the distribution of customers according to their recorded credit default information.

**4. Personal Loan Analysis**

Compares customers with personal loans and customers without personal loans.

It provides an overview of personal loan distribution.

### Business Value

The Financial Analysis dashboard provides an overview of customer financial characteristics.

It helps understand account balance patterns, loan distribution, and credit default information.

These insights can support customer segmentation and financial profile analysis.

---

# 📞 DASHBOARD 4: CAMPAIGN PERFORMANCE

## 4. Dashboard Purpose

The Campaign Performance dashboard focuses on evaluating marketing campaign activity and customer interactions.

Marketing campaigns involve contacting customers through different communication methods to promote banking products.

This dashboard analyses current campaign contacts, previous campaign interactions, contact methods, and previous campaign outcomes.

It helps understand how marketing activities are distributed across customers and how previous campaign results are recorded.

### Key Performance Indicators (KPIs)

**1. Total Campaign Contacts**

Displays the total number of contacts recorded during the current marketing campaign.

It represents the sum of the contact counts across customer records.

**2. Average Campaign Contacts**

Displays the average number of times customers were contacted during the current campaign.

It helps understand the average contact frequency per customer.

**3. Successful Previous Campaigns**

Displays the number of customer records with a successful previous campaign outcome.

It helps understand the historical success records in the dataset.

**4. Previous Campaign Contacts**

Displays the total number of contacts made before the current campaign.

It provides information about previous marketing interactions.

### Dashboard Visualizations

**1. Current Campaign Contact Analysis**

Displays the number of contacts made to customers during the current campaign.

It helps understand how frequently customers were contacted.

**2. Monthly Campaign Analysis**

Shows campaign activity across different months.

It helps compare the distribution of campaign activity across the recorded months.

**3. Contact Method Analysis**

Displays campaign information based on different communication methods.

It helps compare how customer interactions are distributed across contact channels.

**4. Previous Campaign Outcome Analysis**

Shows the distribution of previous campaign outcomes.

The outcome categories include success, failure, and other recorded outcomes.

It helps understand historical campaign results and customer interaction patterns.

### Business Value

The Campaign Performance dashboard helps understand marketing activity and customer contact patterns.

It provides useful information about campaign frequency, previous campaign outcomes, and communication methods.

These insights can support the evaluation and planning of future marketing campaigns.

---

## 📊 8. KEY PROJECT FINDINGS

The analysis was performed on 45,211 customer records.

The following are the major numerical findings:

| Metric | Result |
|---|---:|
| Total Customers | 45,211 |
| Total Subscriptions | 5,289 |
| Non-Subscriptions | 39,922 |
| Subscription Rate | 11.70% |
| Average Customer Age | 40.94 Years |

### Subscription Performance

- A total of 5,289 customer records were marked as subscribed.
- A total of 39,922 customer records were marked as not subscribed.
- The overall subscription rate was approximately 11.70%.
- Most customer records in the dataset were associated with non-subscription outcomes.

### Customer Analysis

- Customer demographics provide an overview of age, occupation, education, and marital status.
- Financial information provides an understanding of account balances and loan-related characteristics.
- Customer segmentation can help organize the customer base into meaningful groups.

### Campaign Analysis

- Current campaign contacts help measure marketing activity.
- Previous campaign contacts provide information about historical customer interactions.
- Previous campaign outcomes help understand recorded campaign results.
- Contact method analysis provides a comparison of communication channels.

---

## 🧮 9. DAX MEASURES USED IN POWER BI

DAX (Data Analysis Expressions) was used to calculate important business KPIs and analytical measures.

### 1. Total Customers

```dax
Total Customers =
COUNTROWS('bank_cleaned')
```

### 2. Total Subscriptions

```dax
Total Subscriptions =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[y] = "yes"
)
```

### 3. Non-Subscriptions

```dax
Non Subscriptions =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[y] = "no"
)
```

### 4. Subscription Rate

```dax
Subscription Rate =
DIVIDE(
    [Total Subscriptions],
    [Total Customers],
    0
)
```

### 5. Average Customer Age

```dax
Average Customer Age =
AVERAGE('bank_cleaned'[age])
```

### 6. Average Account Balance

```dax
Average Account Balance =
AVERAGE('bank_cleaned'[balance])
```

### 7. Married Customers

```dax
Married Customers =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[marital] = "married"
)
```

### 8. Single Customers

```dax
Single Customers =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[marital] = "single"
)
```

### 9. Housing Loan Customers

```dax
Housing Loan Customers =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[housing] = "yes"
)
```

### 10. Personal Loan Customers

```dax
Personal Loan Customers =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[loan] = "yes"
)
```

### 11. Total Campaign Contacts

```dax
Total Campaign Contacts =
SUM('bank_cleaned'[campaign])
```

### 12. Average Campaign Contacts

```dax
Average Campaign Contacts =
AVERAGE('bank_cleaned'[campaign])
```

### 13. Successful Previous Campaigns

```dax
Successful Previous Campaigns =
CALCULATE(
    COUNTROWS('bank_cleaned'),
    'bank_cleaned'[poutcome] = "success"
)
```

### 14. Previous Campaign Contacts

```dax
Previous Campaign Contacts =
SUM('bank_cleaned'[previous])
```

**Note:** These are DAX measures. They respond dynamically to relevant report filters and slicers. The successful previous campaigns measure counts customer records with a successful previous outcome, rather than distinct marketing campaigns.

---

## 💡 10. BUSINESS INSIGHTS AND RECOMMENDATIONS

The dashboards provide a foundation for understanding customer characteristics and marketing campaign activity.

Based on the analytical areas covered, the following recommendations can support better marketing planning.

### 1. Customer Segmentation

Banks can group customers according to demographic and financial characteristics.

This can help organize marketing activities around different customer segments.

### 2. Targeted Marketing

Marketing teams can use customer analysis to plan relevant campaigns for different customer groups.

### 3. Campaign Optimization

Campaign contact frequency can be reviewed to understand how frequently customers are contacted.

This can help evaluate campaign efficiency.

### 4. Contact Method Evaluation

Different communication methods can be compared using campaign outcome information.

This can help marketing teams review their communication strategies.

### 5. Historical Campaign Analysis

Previous campaign outcomes can be analysed to understand historical customer responses.

### 6. Data-Driven Decision Making

Power BI dashboards allow users to explore customer and campaign information through interactive filters and visualizations.

This supports more informed business analysis.

---

## ⚠️ 11. PROJECT LIMITATIONS

- The analysis is based on historical banking customer and campaign records.
- The dataset represents a particular banking institution and marketing context.
- The analysis identifies patterns but does not establish causal relationships.
- The duration variable is known only after a call and should not be used for pre-contact prediction.
- Historical campaign outcomes do not guarantee future campaign performance.
- Financial and demographic characteristics alone cannot fully explain customer subscription decisions.

---

## 📁 12. PROJECT STRUCTURE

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

## 🚀 13. PROJECT OUTCOME

This project demonstrates the complete data analytics workflow, starting from raw dataset inspection and data cleaning to Exploratory Data Analysis, KPI development, and interactive dashboard creation.

The project provides four different analytical perspectives:

1. **Banking Overview:** Understands the overall customer base and subscription distribution.
2. **Customer Demographics:** Analyses the demographic characteristics of customers.
3. **Financial Analysis:** Examines customer financial and loan-related information.
4. **Campaign Performance:** Evaluates marketing activity and previous campaign outcomes.

By combining Python and Power BI, this project converts raw banking data into meaningful business information.

The final dashboards provide a structured and interactive way to explore customer behaviour and marketing campaign performance.

---

## 📚 14. SKILLS DEMONSTRATED

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Microsoft Power BI
- Data Modeling and Visualization
- DAX Measures
- KPI Development
- Business Intelligence
- Analytical Thinking
- Business Insights and Reporting

---

## 👨‍💻 15. AUTHOR

**Project Title:** Banking Customer & Campaign Analysis

**Project Domain:** Banking | Financial Services | Data Analytics | Business Intelligence

**Tools Used:** Python | Pandas | NumPy | Matplotlib | Seaborn | Power BI | DAX

**Project Type:** End-to-End Data Analytics Project

---

## ⭐ THANK YOU

Thank you for taking the time to explore my Banking Customer & Campaign Analysis project.

This project represents my practical learning and application of Python, data analysis, data visualization, Power BI, and business intelligence concepts.
