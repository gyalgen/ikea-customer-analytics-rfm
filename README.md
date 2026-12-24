# ikea-customer-analytics-rfm
Customer Analytics &amp; RFM Segmentation for IKEA Gifting Company using Python, SQL Server &amp; Power BI

## Overview

This project focuses on **Customer Analytics and RFM (Recency, Frequency, Monetary) Segmentation** for an IKEA Gifting company.  

The main goal was to analyze customer purchasing behavior, segment customers into meaningful groups, and generate actionable business insights that can help improve marketing strategies, customer retention, and revenue growth.

I used a complete data pipeline involving **data extraction, cleaning, transformation (ETL)**, RFM analysis in Python, and finally built an interactive **Power BI dashboard** for business stakeholders.
## Objectives

- Understand customer buying patterns
- Segment customers using RFM analysis
- Identify high-value, loyal, at-risk, and lost customers
- Provide data-driven recommendations for marketing and retention
- Create an interactive dashboard for easy decision-making

## What is RFM Segmentation?

| Metric       | Meaning                                      |
|--------------|----------------------------------------------|
| **Recency**  | How recently a customer made a purchase      |
| **Frequency**| How often a customer makes purchases         |
| **Monetary** | How much money a customer has spent          |

Based on RFM scores, customers were divided into segments such as:

- Champions
- Loyal Customers
- Potential Loyalists
- At Risk
- Hibernating
- Lost Customers

---## Tech Stack

- **Programming:** Python (Pandas, NumPy)
- **Data Processing:** ETL Pipeline
- **Database:** Microsoft SQL Server
- **Spreadsheet:** Microsoft Excel
- **Visualization & Dashboard:** Power BI
- **Environment:** Jupyter Notebook

---

## Project Workflow

1. **Data Extraction** – Extracted customer transaction data from SQL Server
2. **Data Cleaning & Preprocessing** – Handled missing values, duplicates, and data type issues
3. **Feature Engineering** – Calculated Recency, Frequency, and Monetary values
4. **RFM Scoring & Segmentation** – Assigned scores and created customer segments
5. **Analysis & Insights** – Identified key patterns and business opportunities
6. **Dashboard Development** – Built interactive Power BI dashboard

---

## Project Structure
ikea-customer-analytics-rfm/
├── notebooks/
│ └── rfm_segmentation_analysis.ipynb
├── sql/
│ └── data_extraction_queries.sql
├── etl/
│ └── data_cleaning_transformation.py
├── powerbi/
│ └── dashboard_screenshots/
│ └── ikea_rfm_dashboard.pbix # (optional)
├── data/
│ └── sample_data/ # Anonymized sample only
├── images/
│ └── dashboard_preview.png
├── requirements.txt
└── README.md
<img width="1182" height="727" alt="image" src="https://github.com/user-attachments/assets/42619a15-0d97-44f1-a6df-fa081c0fb0f3" />
<img width="1180" height="741" alt="Screenshot 2026-12-24 200520" src="https://github.com/user-attachments/assets/2e207952-cc28-4c8f-a5b0-878fb4ffd830" />




## Key Insights (Example – Customize with your actual findings)

- Identified top Champions who contribute the highest revenue
- Detected customers who are At Risk of churning
- Found opportunities to re-engage Hibernating and Lost customers
- Analyzed purchase trends across different customer segments

---

## Power BI Dashboard

The interactive dashboard includes:

- RFM Segment Distribution
- Revenue contribution by segment
- Customer Lifetime Value overview
- Recency vs Frequency analysis
- Filters for time period, product category, and location


---

## How to Run

1. Clone the repository
```bash
git clone https://github.com/your-username/ikea-customer-analytics-rfm.git
cd ikea-customer-analytics-rfm
Install Python dependencies
Bash
pip install -r requirements.txt
Open the Jupyter Notebook
Bash
jupyter notebook notebooks/rfm_segmentation_analysis.ipynb
Open the Power BI file (.pbix) to explore the interactive dashboard.
Requirements
Text
pandas
numpy
matplotlib
seaborn
openpyxl
pyodbc
Business Impact
This analysis helps the business to:

Target high-value customers with personalized offers
Design win-back campaigns for at-risk customers
Optimize marketing budget based on customer segments
Improve overall customer retention and lifetime value
Author
Your Name
Aspiring Data Analyst | Customer Analytics | Power BI | Python
