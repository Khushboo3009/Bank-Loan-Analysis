# Bank Loan Analysis

## 📌 Project Overview

This project analyzes a bank loan portfolio to understand lending performance, borrower characteristics, repayment behavior, and credit risk. The analysis combines **SQL-style KPI analysis, Python-based exploratory data analysis, and an interactive Power BI dashboard** to transform raw loan records into meaningful business insights.

The project focuses on answering questions such as:

- How many loan applications were received?
- How much money was funded and how much has been received?
- What percentage of loans are performing well versus charged off?
- How do loan applications and funding change over time?
- Which states, loan purposes, employment categories, and home ownership groups contribute most to the portfolio?
- What patterns can help identify areas of financial risk?

---

## 🎯 Business Objectives

The main objectives of this project are to:

1. Analyze the overall performance of the bank loan portfolio.
2. Monitor key lending KPIs such as applications, funded amount, repayments, interest rate, and DTI.
3. Classify loans into **Good Loans** and **Bad Loans**.
4. Identify monthly lending and repayment trends.
5. Analyze regional and customer-level lending patterns.
6. Explore the impact of loan purpose, term, employment length, and home ownership on loan funding.
7. Build an interactive dashboard that supports data-driven decision-making.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Python** | Data analysis and exploratory analysis |
| **Pandas** | Data cleaning and manipulation |
| **NumPy** | Numerical operations |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical visualization |
| **Plotly** | Interactive visualizations |
| **Power BI** | Interactive dashboard development |
| **Excel / CSV** | Dataset storage and handling |
| **Jupyter Notebook** | Analysis workflow and documentation |

---

## 📂 Project Structure

```text
Bank Loan Analysis/
│
├── Bank Loan Analysis.ipynb          # Python analysis notebook
├── Power BI BAnk Loan.pbix           # Interactive Power BI dashboard
├── Dataset
│        ├── financial_loan.xlsx      # Main dataset
├── Dashboard Preview                 # Dashboard preview
│        ├──1.png                     
│        ├──2.png
│        ├──3.png                 
│
├── README.md                         # Project documentation
├── PROJECT_REPORT.md                 # Detailed project report
│
├── Problem Statement.docx            # Business problem statement
├── Terminologies in Data.docx        # Dataset terminology reference
├── Query Doc.docx                    # Analysis query reference

```

---

## 📊 Dataset Description

The dataset contains **38,576 loan records** and **24 columns** covering borrower details, loan characteristics, payment information, and loan performance.

### Important Fields

| Column | Description |
|---|---|
| `id` | Unique loan identifier |
| `address_state` | Borrower's state |
| `emp_length` | Employment length |
| `home_ownership` | Home ownership status |
| `issue_date` | Loan issue date |
| `loan_status` | Current status of the loan |
| `purpose` | Purpose of the loan |
| `term` | Loan repayment term |
| `annual_income` | Borrower's annual income |
| `dti` | Debt-to-Income ratio |
| `int_rate` | Interest rate |
| `loan_amount` | Total loan amount funded |
| `installment` | Monthly installment amount |
| `total_payment` | Total amount received from the borrower |
| `grade` / `sub_grade` | Credit risk classification |

---

## 📈 Key Performance Indicators

Based on the dataset used in this project:

| KPI | Value |
|---|---:|
| Total Loan Applications | **38,576** |
| Latest Month in Dataset | **December 2021** |
| Month-to-Date Applications | **4,314** |
| Total Funded Amount | **$435.76M** |
| Month-to-Date Funded Amount | **$53.98M** |
| Total Amount Received | **$473.07M** |
| Month-to-Date Amount Received | **$58.07M** |
| Average Interest Rate | **12.05%** |
| Average DTI | **13.33%** |
| Good Loans | **33,243 (86.18%)** |
| Bad Loans / Charged Off | **5,333 (13.82%)** |

> **Good Loans:** Fully Paid + Current  
> **Bad Loans:** Charged Off

---

## 🔍 Analysis Performed

### 1. Overall Portfolio Performance
The project evaluates the total number of loan applications, total funded amount, total repayments, average interest rate, and average debt-to-income ratio.

### 2. Good Loan vs Bad Loan Analysis
Loans are segmented based on their status:

- **Good Loans:** Fully Paid and Current
- **Bad Loans:** Charged Off

This helps measure the quality and risk profile of the lending portfolio.

### 3. Monthly Trend Analysis
Monthly trends are analyzed for:

- Loan applications
- Total funded amount
- Total amount received

These trends help identify changes in lending activity over time.

### 4. Regional Analysis
Loan funding is analyzed by borrower state to identify geographic concentration and high-volume regions.

### 5. Loan Term Analysis
The portfolio is compared across different loan terms to understand borrower repayment preferences and funding distribution.

### 6. Employment Length Analysis
Funding patterns are analyzed by employment duration to understand borrower stability characteristics.

### 7. Loan Purpose Analysis
Loans are categorized by purpose to identify major reasons borrowers seek financing.

### 8. Home Ownership Analysis
Borrowers are segmented by home ownership status to explore customer profile differences.

---

## 📊 Dashboard Preview

![Bank Loan Analysis Dashboard](Dashboard%20Preview/1.png)

The Power BI dashboard provides interactive analysis of:

- Total loan applications
- Total funded amount
- Total amount received
- Average interest rate
- Average DTI
- Good vs bad loan percentage
- Monthly lending trends
- State-wise analysis
- Loan purpose distribution
- Loan term analysis
- Employment length analysis
- Home ownership analysis

---

## 🐍 How to Run the Python Analysis

### 1. Clone the Repository

```bash
git clone https://github.com/khushboo3009/Bank-Loan-Analysis.git
cd Bank-Loan-Analysis
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn plotly openpyxl
```

### 3. Open the Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Bank Loan Analysis.ipynb
```

### Important Note

If the dataset path inside the notebook points to a local system path, update it to a relative path before running:

```python
df = pd.read_excel("financial_loan.xlsx")
```

This makes the notebook portable and easier for others to run after cloning the repository.

---

## 📊 How to Use the Power BI Dashboard

1. Install **Power BI Desktop**.
2. Open the file:

```text
Power BI BAnk Loan.pbix
```

3. Refresh the dataset if required.
4. Use filters and visuals to explore loan performance across different dimensions.

---

## 💡 Key Insights

- The portfolio contains **38,576 loan applications** with total funding of **$435.76M**.
- Good loans account for approximately **86.18%** of all applications, indicating that most loans are either current or fully paid.
- Charged-off loans represent approximately **13.82%** of the portfolio and require focused risk monitoring.
- The analysis highlights how lending activity varies across time, geography, loan purpose, and borrower characteristics.
- Funding and repayment metrics can be used together to monitor portfolio performance and lending effectiveness.

### Top States by Total Funding

| State | Total Funded Amount |
|---|---:|
| CA | $78.48M |
| NY | $42.08M |
| TX | $31.24M |
| FL | $30.05M |
| NJ | $21.66M |

### Top Loan Purposes by Total Funding

| Loan Purpose | Total Funded Amount |
|---|---:|
| Debt Consolidation | $232.46M |
| Credit Card | $58.89M |
| Home Improvement | $33.35M |
| Other | $31.16M |
| Small Business | $24.12M |

---

## 🚀 Future Improvements

Possible enhancements for this project include:

- Adding predictive models for loan default risk.
- Performing deeper customer segmentation.
- Creating automated data refresh pipelines.
- Adding anomaly detection for unusual repayment patterns.
- Integrating additional external economic indicators.
- Publishing an online version of the dashboard.
- Improving the notebook with reusable functions and configuration files.

---

## 📌 Conclusion

This project demonstrates an end-to-end data analytics workflow for a banking use case. By combining Python, Power BI, and structured KPI analysis, the project converts raw loan data into actionable insights about portfolio performance, borrower behavior, and credit risk.

It is designed as a portfolio project that showcases skills in:

- Data cleaning
- Exploratory data analysis
- KPI development
- Financial analysis
- Risk segmentation
- Data visualization
- Dashboard development
- Business insight generation

---

## 👤 Author

**Khushboo**

If you found this project useful, consider giving the repository a ⭐ on GitHub.
