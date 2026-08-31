# Bank Loan Analysis – Project Report

## 1. Executive Summary

The **Bank Loan Analysis** project evaluates the performance of a lending portfolio using historical loan application and repayment data. The purpose of the analysis is to provide a clear view of loan volume, funding, repayment performance, borrower characteristics, and credit risk.

The project uses a dataset containing **38,576 loan records** and applies data analysis techniques through **Python, Jupyter Notebook, Excel/CSV, and Power BI**. The resulting analysis supports business users in monitoring lending performance and identifying patterns that may influence portfolio quality.

The analysis shows that the portfolio generated a total funded amount of **$435.76M**, while total payments received reached **$473.07M**. Good loans represent **86.18%** of the portfolio, while charged-off loans account for **13.82%**, highlighting the importance of ongoing credit risk monitoring.

---

## 2. Business Problem

Banks and financial institutions manage large numbers of loans across different customer groups, regions, purposes, and risk categories. Without a structured analytical approach, it can be difficult to monitor portfolio performance and identify areas requiring attention.

The key business challenge addressed by this project is:

> **How can loan data be transformed into meaningful performance and risk insights that support better lending and portfolio management decisions?**

To address this problem, the project focuses on measuring lending activity, repayment performance, loan quality, and customer segmentation.

---

## 3. Project Objectives

The objectives of the project are:

1. Measure the overall volume of loan applications.
2. Calculate the total amount funded by the institution.
3. Measure the total amount received from borrowers.
4. Analyze average interest rates and debt-to-income ratios.
5. Segment loans into good and bad loan categories.
6. Study monthly trends in loan applications, funding, and repayments.
7. Analyze lending patterns across states.
8. Examine borrower characteristics such as employment length and home ownership.
9. Identify major loan purposes.
10. Present insights through an interactive Power BI dashboard.

---

## 4. Dataset Overview

The dataset contains **38,576 records** and **24 variables**.

The data includes information related to:

- Loan identification
- Borrower location
- Employment information
- Home ownership
- Loan issue dates
- Loan status
- Loan purpose
- Credit grade and sub-grade
- Loan term
- Annual income
- Debt-to-income ratio
- Interest rate
- Loan amount
- Installment amount
- Total payment received

The analysis period in the dataset spans from **January 2021 to December 2021**.

---

## 5. Methodology

The project follows a structured analytics workflow.

### Step 1: Data Collection

The loan dataset is available in both Excel and CSV formats.

### Step 2: Data Understanding

The dataset was examined to identify:

- Number of rows and columns
- Data types
- Numerical distributions
- Important financial and customer attributes

### Step 3: Data Preparation

The analysis relies on structured fields such as:

- `issue_date`
- `loan_status`
- `loan_amount`
- `total_payment`
- `int_rate`
- `dti`

Date fields are used for time-based analysis, while categorical variables are used for customer and portfolio segmentation.

### Step 4: KPI Development

Key performance indicators were calculated to evaluate portfolio health.

### Step 5: Exploratory Analysis

The portfolio was analyzed across time, geography, loan characteristics, and borrower characteristics.

### Step 6: Visualization

Python visualizations and Power BI dashboards were used to communicate findings.

---

## 6. Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Loan Applications | **38,576** |
| Month-to-Date Applications (December 2021) | **4,314** |
| Total Funded Amount | **$435.76M** |
| MTD Funded Amount | **$53.98M** |
| Total Amount Received | **$473.07M** |
| MTD Amount Received | **$58.07M** |
| Average Interest Rate | **12.05%** |
| Average DTI | **13.33%** |
| Good Loan Applications | **33,243** |
| Good Loan Percentage | **86.18%** |
| Bad Loan Applications | **5,333** |
| Bad Loan Percentage | **13.82%** |

---

## 7. Loan Quality Analysis

### Good Loans

Good loans are defined as loans with the following statuses:

- Fully Paid
- Current

The dataset contains **33,243 good loans**, representing **86.18%** of all applications.

The total funded amount associated with good loans is **$370.22M**.

### Bad Loans

Bad loans are defined as loans with the status:

- Charged Off

The dataset contains **5,333 charged-off loans**, representing **13.82%** of the portfolio.

The total funded amount associated with bad loans is **$65.53M**.

### Interpretation

The good loan percentage indicates that the majority of the portfolio is performing positively. However, the charged-off segment represents a meaningful area of credit risk. Monitoring this segment can help decision-makers improve lending policies, borrower assessment, and risk controls.

---

## 8. Trend Analysis

### Monthly Loan Applications

Monthly analysis of loan applications helps identify periods of increased or reduced lending activity. This information can support:

- Demand forecasting
- Resource planning
- Seasonal trend analysis
- Marketing strategy evaluation

### Monthly Funded Amount

Tracking funded amounts over time provides insight into how much capital is being deployed during different periods.

### Monthly Amount Received

Monitoring repayments over time helps evaluate cash inflows and portfolio performance.

Together, these three metrics provide a broad view of the lending lifecycle: **application → funding → repayment**.

---

## 9. Regional Analysis

The project analyzes loan funding by borrower state.

The top five states by funded amount are:

| Rank | State | Total Funded Amount |
|---|---|---:|
| 1 | CA | $78.48M |
| 2 | NY | $42.08M |
| 3 | TX | $31.24M |
| 4 | FL | $30.05M |
| 5 | NJ | $21.66M |

Regional analysis can help identify geographic concentration in the portfolio. High concentrations may indicate strong market demand, but they can also increase exposure to region-specific economic risks.

---

## 10. Loan Purpose Analysis

Loan purpose is an important factor for understanding why customers seek financing.

The largest loan purposes by funded amount are:

| Rank | Purpose | Total Funded Amount |
|---|---|---:|
| 1 | Debt Consolidation | $232.46M |
| 2 | Credit Card | $58.89M |
| 3 | Home Improvement | $33.35M |
| 4 | Other | $31.16M |
| 5 | Small Business | $24.12M |

This analysis can help financial institutions understand customer needs and potentially design specialized lending products.

---

## 11. Borrower Profile Analysis

### Employment Length

Employment length is used to explore borrower stability. Comparing funded amounts across employment categories helps identify the customer segments receiving the largest share of lending.

### Home Ownership

Borrowers are categorized based on home ownership status, such as:

- Rent
- Mortgage
- Own

This provides an additional perspective on borrower characteristics and lending distribution.

### Debt-to-Income Ratio

The average DTI across the portfolio is **{metrics["avg_dti"]:.2f}%**.

DTI is an important financial risk indicator because it reflects the relationship between a borrower's debt obligations and income.

---

## 12. Loan Characteristics Analysis

### Loan Term

Loan terms are analyzed to compare lending across repayment durations.

### Interest Rate

The average portfolio interest rate is **{metrics["avg_int"]:.2f}%**.

Interest rates can be analyzed alongside loan status and credit grades to understand the relationship between pricing and credit risk.

### Credit Grade

Loan grades and sub-grades provide a structured classification of borrower credit quality. These categories can be used to investigate whether riskier grades are associated with different loan outcomes.

---

## 13. Dashboard Design

The Power BI dashboard was designed to provide a consolidated view of the portfolio.

### Main Dashboard Components

- KPI cards for major performance indicators
- Monthly trend charts
- Good loan vs bad loan analysis
- State-wise funding analysis
- Loan purpose distribution
- Loan term comparison
- Employment length analysis
- Home ownership analysis

The dashboard enables users to move from high-level KPIs to detailed portfolio segments.

---

## 14. Key Findings

The analysis produced several important observations:

1. The portfolio contains **{metrics["total_apps"]:,} loan applications**.
2. Total lending reached **{money(metrics["funded"])}**.
3. Total payments received reached **{money(metrics["received"])}**.
4. Good loans account for **{metrics["good_pct"]:.2f}%** of the portfolio.
5. Charged-off loans account for **{metrics["bad_pct"]:.2f}%**, making them an important area for risk monitoring.
6. Loan activity can be examined across monthly, regional, and customer dimensions.
7. Loan purpose, employment length, home ownership, and loan term provide useful borrower segmentation perspectives.
8. The Power BI dashboard provides an accessible interface for monitoring portfolio KPIs and trends.

---

## 15. Recommendations

Based on the analysis, the following recommendations can be considered:

### 1. Strengthen Credit Risk Monitoring

The charged-off loan segment should be monitored closely to identify patterns associated with default.

### 2. Analyze High-Risk Customer Segments

Further analysis could compare charged-off loans against:

- Credit grade
- Interest rate
- DTI
- Employment length
- Loan purpose
- Home ownership

### 3. Monitor Geographic Concentration

States with high funding volumes should be monitored for concentration risk.

### 4. Develop Predictive Models

Machine learning models could be introduced to predict the probability of loan default.

### 5. Automate Reporting

The dashboard can be connected to automated data pipelines for regular portfolio monitoring.

---

## 16. Future Scope

Future improvements could include:

- Loan default prediction models
- Customer segmentation using clustering
- Credit risk scoring
- Time-series forecasting
- Automated ETL pipelines
- Real-time dashboard refresh
- External economic data integration
- Advanced anomaly detection

---

## 17. Technical Skills Demonstrated

This project demonstrates practical skills in:

- Data analysis
- Data cleaning
- Exploratory data analysis
- Financial KPI calculation
- Risk analysis
- Python programming
- Pandas and NumPy
- Data visualization
- Power BI dashboard development
- Business intelligence
- Financial data interpretation

---

## 18. Conclusion

The Bank Loan Analysis project demonstrates how raw financial data can be transformed into actionable business intelligence.

By combining Python analysis with an interactive Power BI dashboard, the project provides a comprehensive view of lending activity, repayment performance, customer characteristics, and portfolio risk.

The analysis shows a portfolio with a strong proportion of good loans while also highlighting the need to monitor charged-off loans and other risk indicators. The resulting framework can support financial institutions in making more informed lending, risk management, and portfolio monitoring decisions.
