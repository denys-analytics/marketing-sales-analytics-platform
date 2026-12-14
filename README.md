<p align="center">
  <img src="cover-marketing-sales-analytics.png" alt="Marketing & Sales Analytics Platform" />
</p>

# 📊 Marketing & Sales Analytics Platform

**End-to-End Analytics Solution for CRM, Marketing, Sales Performance, Forecasting, and Business Decision Support.**

This project simulates a real-world business analytics environment where raw CRM data is transformed into actionable insights through data cleaning, KPI monitoring, sales funnel analysis, unit economics, forecasting, and interactive dashboards.

The platform integrates marketing, sales, and customer analytics into a single analytical workflow, helping stakeholders make data-driven decisions based on measurable business outcomes.

## Key Project Results

✅ Built 50+ business KPIs

✅ Developed customer acquisition and conversion analytics

✅ Implemented ARIMA & SARIMA forecasting models

✅ Created unit economics framework (CAC, CLTV, GP, CM)

✅ Built executive dashboard in Dash & Plotly

✅ Simulated growth initiatives using HADI methodology

---

# 🎯 Business Problem

Organizations often collect large amounts of CRM data but struggle to transform it into actionable business insights.

This project addresses key business questions:

- Which acquisition channels generate the highest ROI?
- What factors influence conversion rates?
- Which customer segments are most profitable?
- How can customer acquisition costs be optimized?
- Which products generate the highest revenue?
- What revenue trends can be expected in the future?
- Which growth initiatives should be prioritized?

---

# 🚀 Business Impact

The project demonstrates how analytics can support strategic decision-making by:

✅ Identifying top-performing marketing channels

✅ Measuring sales team effectiveness

✅ Detecting conversion bottlenecks in the sales funnel

✅ Improving customer acquisition efficiency

✅ Evaluating product profitability

✅ Forecasting future revenue trends

✅ Testing business growth initiatives before implementation

---

# 🛠 Technology Stack

### Data Processing & Analysis

- Python
- Pandas
- NumPy

### Data Visualization

- Plotly
- Dash
- Matplotlib
- Seaborn

### Forecasting

- ARIMA
- SARIMA
- Statsmodels

### Business Analytics

- CRM Analytics
- Funnel Analysis
- Unit Economics
- Marketing Attribution
- Customer Segmentation
- HADI Framework

### Development Environment

- Jupyter Notebook
- VS Code

---

# 📸 Dashboard Preview

Here are several screenshots from the interactive Dash dashboard.

<p align="center">
  <img src="reports/18.png" alt="Revenue jump by Scenario (TOTAL)" width="600" />
</p>

<p align="center">
  <img src="reports/1.png" alt="Full Project Dashboard – Deals by Month" width="600" />
</p>

<p align="center">
  <img src="reports/2.png" alt="Full Project Dashboard – Pipeline Overview" width="600" />
</p>

<p align="center">
  <img src="reports/3.png" alt="Daily & Monthly Total Revenue" width="600" />
</p>

<p align="center">
  <img src="reports/16.png" alt="Unit Economics Metrics Diagram" width="600" />
</p>

---

# 📈 Key Metrics Tracked

| Category | Metrics |
|-----------|-----------|
| Sales | Revenue, Deals, Conversion Rate |
| Marketing | CAC, Cost per Lead, Source Efficiency |
| Customer | AOV, CLTV |
| Operations | Manager Performance, Deal Duration |
| Product | Revenue by Product, Product Mix |
| Unit Economics | GP, CM, CAC Payback |
| Forecasting | Trend, Seasonality, Growth Scenarios |

---

# 📂 Project Structure

```text
analytics_project/
│
├── data/
│   ├── Calls (CRM).xlsx
│   ├── Contacts (CRM).xlsx
│   ├── Deals (CRM).xlsx
│   ├── Spend (CRM).xlsx
│   └── city_coords_full.csv
│
├── notebooks/
│   ├── 01.Data_Cleaning.ipynb
│   ├── 02.Descriptive_Statistics_and_Basic_Deals_Analysis.ipynb
│   ├── 03.Campaign_Effectiveness_Analysis.ipynb
│   ├── 04.Sales_Department_Efficiency_Analysis.ipynb
│   ├── 05.Geography_and_German_Level_Analysis.ipynb
│   ├── 06.Unit_Economics_and_Growth_Hypotheses.ipynb
│   └── 07.Dashboard.ipynb
│
├── reports/
│   └── screenshots.pdf
│
└── README.md
```

---

# 🔹 Data Cleaning & Preparation

The analytical workflow begins with four raw CRM datasets:

- Calls
- Contacts
- Deals
- Marketing Spend

Data preparation includes:

- Duplicate removal
- Missing value handling
- Data type corrections
- Category normalization
- Date standardization
- Removal of non-informative CRM fields

The output is a fully cleaned analytical dataset ready for business analysis.

---

# 🔍 Exploratory Data Analysis (EDA)

Performed in **02.Descriptive_Statistics_and_Basic_Deals_Analysis.ipynb**

Key analyses include:

- Summary statistics
- Revenue distributions
- Conversion analysis
- Outlier detection
- Product mix analysis
- Deal stage analysis
- Source performance overview

---

# 📣 Marketing Performance Analysis

Performed in **03.Campaign_Effectiveness_Analysis.ipynb**

Main objectives:

- Evaluate campaign efficiency
- Measure acquisition channel performance
- Compare paid vs organic sources
- Analyze budget allocation effectiveness

Metrics:

- Conversion Rate (CR)
- Revenue
- Average Order Value (AOV)
- Cost per Acquisition (CAC)

---

# 👨‍💼 Sales Department Analytics

Performed in **04.Sales_Department_Efficiency_Analysis.ipynb**

Analysis includes:

- Manager rankings
- Revenue contribution
- Deal conversion rates
- Average deal duration
- Lost deal reason analysis

Examples of analyzed loss reasons:

- Doesn't Answer
- Duplicate
- Changed Decision
- No Budget

---

# 🌍 Geographic & Customer Analysis

Performed in **05.Geography_and_German_Level_Analysis.ipynb**

Focus areas:

### Geographic Insights

- Revenue by city
- Conversion by city
- Deal volume by region

### Customer Segmentation

- German language level analysis (A0-C2)
- Customer segment comparison
- Conversion rate by segment

---

# 💰 Unit Economics Modeling

Performed in **06.Unit_Economics_and_Growth_Hypotheses.ipynb**

Core metrics:

- UA (Users Acquired)
- B (Buyers)
- T (Transactions)
- AOV (Average Order Value)
- APC (Average Purchase Count)
- CAC (Customer Acquisition Cost)
- CLTV (Customer Lifetime Value)
- GP (Gross Profit)
- CM (Contribution Margin)

The model identifies:

- Most profitable products
- Most profitable acquisition channels
- Weak-performing segments
- Opportunities for margin improvement

---

# 📈 Forecasting

Forecasting models were developed to estimate future revenue trends.

Implemented models:

### ARIMA

Used for trend forecasting and baseline projections.

### SARIMA

Used for seasonal trend forecasting and scenario analysis.

Business outcomes:

- Revenue forecasting
- Seasonality detection
- Growth planning support
- Risk assessment

---

# 🧪 HADI Growth Framework

The project incorporates a complete HADI methodology:

**Hypothesis → Action → Data → Insight**

Tested hypotheses include:

### H1
Increase Conversion Rate by 10% through manager training.

### H2
Increase user acquisition by 20% through marketing budget expansion.

### H3
Reduce acquisition costs by shutting down non-performing channels.

### H4
Improve conversion using German-level customer segmentation.

### H5
Increase repeat purchases through follow-up automation.

Each hypothesis contains:

- Business hypothesis
- Expected impact
- Analytical validation
- Final recommendation

---

# 📊 Interactive Dashboard

Developed using **Dash** and **Plotly**.

Dashboard modules:

- Executive KPI Overview
- Sales Funnel Analysis
- Revenue Monitoring
- Marketing Performance
- Product Analytics
- Manager Analytics
- Geographic Insights
- Unit Economics
- Forecasting Scenarios

The dashboard is designed for business users and supports real-time exploratory analysis.

---

# ✨ Project Highlights

- End-to-End Analytics Pipeline
- CRM Data Transformation
- Marketing Attribution Analysis
- Customer Segmentation
- Sales Funnel Analytics
- Unit Economics Modeling
- Forecasting (ARIMA / SARIMA)
- HADI Growth Simulations
- Executive Dash Dashboard

---

# ▶️ Getting Started

You can run the project using:

- Jupyter Notebook
- Visual Studio Code
- Google Colab

Simply open the notebooks located in the `notebooks/` directory and execute them sequentially.

---

# 👤 Author

**Denys Bidiuk**

BI Developer & Data Analyst | Power BI, DAX, SQL, Python & ERP/EDI Data Integration | Logistics & Operations Reporting

Focused on transforming raw business data into actionable insights through analytics, forecasting, and interactive dashboards.
