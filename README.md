# fintech-loan-analysis-bigquery

# 📊 Loan Portfolio Analysis – TheLook Fintech

## 📄 Executive Summary
This project was developed to support TheLook Fintech’s treasury team in monitoring loan portfolio performance and improving data-driven decision-making. The analysis focuses on key financial metrics such as cash flow, loan purpose, and borrower geographic distribution.

Using Google BigQuery, loan data was processed and analyzed to identify trends in loan issuance over time. The results show a consistent increase in the number of loans issued between 2012 and 2019, indicating strong business growth. The highest loan volume reached 51,737 loans, while the lowest was 2,594.

An interactive dashboard was developed using Looker to provide real-time visibility into critical metrics, including total outstanding loan balance, loan status distribution, borrower location, and high-income customer segments. This dashboard enables stakeholders to monitor portfolio health and identify potential risks.

The analysis highlights the importance of tracking loan distribution across regions and borrower characteristics to mitigate concentration risk and improve financial stability.

Based on these findings, it is recommended to enhance borrower segmentation strategies and continuously refine the dashboard based on user feedback to support more targeted and efficient lending decisions.

---

## 🧠 Business Problem
The treasury team at TheLook Fintech needs to better understand and monitor loan performance to ensure sustainable growth and minimize risk.

Key business questions include:
- How can we monitor cash flow to ensure loan funding does not exceed incoming payments?
- What are the main reasons customers apply for loans?
- How are loans distributed geographically?

---

## ⚙️ Data Pipeline

This project follows an end-to-end cloud data analytics workflow:

### 1. Data Collection
- Internal loan dataset (BigQuery)
- External CSV file containing state-to-region mapping (Google Cloud Storage)

### 2. Data Processing (BigQuery)
- Data exploration and schema analysis 
- Data cleaning and deduplication 
- Data transformation using SQL 
- Data enrichment through joins 
- Creation of analytical tables using CTAS (CREATE TABLE AS SELECT)

### 3. Data Analysis
- Aggregation of loan amounts and counts by year 
- Analysis of loan purposes 
- Geographic distribution of loans 
- Identification of key financial metrics (loan amount, interest rate, issue date)

### 4. Data Visualization (Looker)
An interactive dashboard was created to provide insights into loan portfolio performance.

---

## 📊 Dashboard Overview

The dashboard includes the following key visualizations:
- 💰 Total outstanding loan balance (single-value metric with alert threshold) 
- 📊 Loan status distribution (pie chart) 
- 🌍 Top 10 states by number of loans (bar chart) 
- 👤 Top 10 high-income customers (table) 

The dashboard is designed for real-time monitoring and supports data-driven decision-making.

---

## 📈 Key Insights
- Loan issuance has increased significantly from 2012 to 2019, indicating business growth 
- Certain loan purposes appear more frequently and may be associated with higher risk 
- Loan distribution is concentrated in specific regions, increasing exposure risk 
- High-income customers represent an important segment for loan performance 

---

## 💡 Business Recommendations
- Monitor high-risk loan purposes to reduce default probability 
- Ensure a balanced geographic distribution of loans to minimize regional risk 
- Continuously track cash flow to maintain financial stability 
- Develop borrower segmentation strategies to improve targeting and risk management 
---

## 🛠️ Tools & Technologies
- **Google BigQuery** – Data storage and processing 
- **SQL** – Data transformation and analysis 
- **Looker** – Data visualization and dashboard creation 
- **Google Cloud Platform** – Cloud infrastructure 

---

## 📂 SQL Scripts
All SQL queries used in this project are organized in the `/sql` folder, covering:
- Data exploration
- Data ingestion
- Data transformation
- Data cleaning
- Aggregation
- Business analysis queries


---

## 🚀 Conclusion

This project demonstrates the ability to design and implement a complete cloud data analytics solution, from data ingestion and transformation to visualization and business insights. It highlights the importance of data-driven decision-making in financial services and provides a scalable framework for monitoring loan portfolio performance.
