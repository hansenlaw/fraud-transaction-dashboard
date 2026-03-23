# Fraud Transaction Detection Dashboard

### Highlighting 32% of Risky Transactions, Surfacing $1.6M in Potential Fraud Losses — All in One Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-50K_Transactions-blue?style=for-the-badge)

---

## Dashboard Preview

> *Single-page fraud monitoring dashboard — KPI cards, trend line, donut chart, device breakdown, and drill-down transactions table, all cross-filterable.*

### Home Page Thumbnails

| Full Dashboard | KPI Summary | Fraud Trend |
|:---:|:---:|:---:|
| ![Overview](assets/dashboard_overview.png) | ![KPIs](assets/kpi_closeup.png) | ![Trend](assets/fraud_trend.png) |

### Detail Page Screenshots

![Full Dashboard](assets/dashboard_overview.png)
*Complete view — all visuals in default state, no slicers applied*

![KPI Cards](assets/kpi_closeup.png)
*50K transactions monitored · 16,067 fraud cases · $1.6M exposure · 8,963 at-risk users*

![Fraud Trend](assets/fraud_trend.png)
*Monthly fraud vs non-fraud volume across Jan–Dec 2023*

![Device Breakdown](assets/device_breakdown.png)
*100% stacked column — fraud concentration by Mobile, Tablet, and Laptop*

![Top Transactions](assets/top_transactions.png)
*Highest-risk transactions sorted by Risk Score — ready for manual investigation*

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Problem Statement](#problem-statement)
- [Dataset Overview](#dataset-overview)
- [Data Dictionary](#data-dictionary)
- [Key Findings & Insights](#key-findings--insights)
- [Dashboard Architecture](#dashboard-architecture)
- [DAX Measures](#dax-measures)
- [Tools & Technologies](#tools--technologies)
- [How to Use](#how-to-use)
- [Author](#author)

---

## Executive Summary

| Metric | Value |
|:--|:--|
| **Total Transactions** | 50,000 |
| **Fraud Transactions** | 16,067 (32.13%) |
| **Total Fraud Amount** | ~$1.6M |
| **Avg Fraud Value** | ~$99.6 |
| **Unique Users** | 8,963 |
| **Date Range** | Jan 2023 — Dec 2023 |

Built a fraud monitoring dashboard in Power BI to help analysts quickly see where fraud is concentrated, which transactions need investigation first, and how patterns shift month over month.

**Key finding:** Most categorical features (device, location, card type) show nearly identical fraud rates around 32%. The real signal comes from two behavioral columns — **Risk Score** and **Failed Transaction Count (7d)** — which separate fraud from non-fraud far more clearly than any demographic dimension.

---

## Problem Statement

Financial institutions face a growing challenge: **how to quickly identify and act on fraudulent transactions** before they result in significant losses.

The business needs a monitoring tool that can:

1. **Quantify** the scale of the fraud problem over time
2. **Identify** which dimensions (device, card type, merchant, location) carry the highest risk
3. **Surface** the riskiest transactions and users for manual investigation
4. **Enable** stakeholders to slice and filter data across multiple dimensions

---

## Dataset Overview

The dataset contains **50,000 synthetic financial transactions** spanning the full calendar year of **2023** (Jan 1 – Dec 31), with **21 features** covering transaction details, user behavior, and fraud indicators.

### At a Glance

| Property | Detail |
|:--|:--|
| **Rows** | 50,000 |
| **Columns** | 21 |
| **Missing Values** | None |
| **Time Span** | 2023-01-01 to 2023-12-31 |
| **Fraud Rate** | 32.13% (16,067 fraud / 33,933 non-fraud) |
| **Transaction Amount Range** | $0.00 — $1,174.14 |
| **Account Balance Range** | $500.48 — $99,998.31 |

### Distribution Highlights

| Feature | Categories | Distribution |
|:--|:--|:--|
| **Transaction Type** | POS, Online, ATM Withdrawal, Bank Transfer | ~25% each (uniform) |
| **Device Type** | Tablet, Mobile, Laptop | ~33% each (uniform) |
| **Location** | Tokyo, Mumbai, London, Sydney, New York | ~20% each (uniform) |
| **Merchant Category** | Clothing, Groceries, Travel, Restaurants, Electronics | ~20% each (uniform) |
| **Card Type** | Mastercard, Visa, Amex, Discover | ~25% each (uniform) |
| **Authentication Method** | Biometric, PIN, Password, OTP | ~25% each (uniform) |

### Numeric Feature Statistics

| Feature | Mean | Median | Std Dev | Min | Max |
|:--|--:|--:|--:|--:|--:|
| Transaction Amount | $99.41 | $69.66 | $98.69 | $0.00 | $1,174.14 |
| Account Balance | $50,294 | $50,384 | $28,760 | $500 | $99,998 |
| Risk Score | 0.50 | 0.50 | 0.29 | 0.0001 | 1.00 |
| Transaction Distance | 2,499 km | 2,491 km | 1,442 km | 0.25 km | 4,999 km |
| Card Age (days) | 120 | 120 | 69 | 1 | 239 |
| Daily Transaction Count | 7.49 | 7 | 4.04 | 1 | 14 |
| Avg Transaction Amount (7d) | $255.27 | $256.09 | $141.38 | $10.00 | $500.00 |
| Failed Transactions (7d) | 2.00 | 2 | 1.41 | 0 | 4 |

---

## Data Dictionary

| # | Column | Type | Description |
|:-:|:--|:--|:--|
| 1 | `Transaction_ID` | String | Unique identifier for each transaction (e.g., TXN_33553) |
| 2 | `User_ID` | String | Unique identifier for each user (e.g., USER_1834) |
| 3 | `Transaction_Amount` | Float | The monetary amount of the transaction ($0 – $1,174) |
| 4 | `Transaction_Type` | Categorical | Transaction channel: POS, Online, ATM Withdrawal, Bank Transfer |
| 5 | `Timestamp` | Datetime | Date and time of the transaction (2023 full year) |
| 6 | `Account_Balance` | Float | User's account balance at the time of the transaction |
| 7 | `Device_Type` | Categorical | Device used: Mobile, Tablet, Laptop |
| 8 | `Location` | Categorical | Geographic location: New York, London, Tokyo, Mumbai, Sydney |
| 9 | `Merchant_Category` | Categorical | Merchant type: Electronics, Groceries, Clothing, Travel, Restaurants |
| 10 | `IP_Address_Flag` | Binary | Whether the IP address was flagged as suspicious (0 = No, 1 = Yes) |
| 11 | `Previous_Fraudulent_Activity` | Binary | Whether the user has prior fraud history (0 = No, 1 = Yes) |
| 12 | `Daily_Transaction_Count` | Integer | Number of transactions by the user on that day |
| 13 | `Avg_Transaction_Amount_7d` | Float | User's average transaction amount over the past 7 days |
| 14 | `Failed_Transaction_Count_7d` | Integer | Number of failed transactions in the past 7 days |
| 15 | `Card_Type` | Categorical | Card brand: Visa, Mastercard, Amex, Discover |
| 16 | `Card_Age` | Integer | Age of the card in days |
| 17 | `Transaction_Distance` | Float | Distance between transaction and user's usual location (km) |
| 18 | `Authentication_Method` | Categorical | Auth method: PIN, Password, OTP, Biometric |
| 19 | `Risk_Score` | Float | Pre-computed risk score (0.0 – 1.0, higher = riskier) |
| 20 | `Is_Weekend` | Binary | Whether the transaction occurred on a weekend (0 = No, 1 = Yes) |
| 21 | `Fraud_Label` | Binary | **Target variable** — Whether the transaction is fraudulent (0 = No, 1 = Yes) |

---

## Key Findings & Insights

### 1. Overall Fraud Rate: 32%

Out of 50,000 transactions, **16,067 (32.13%) are labeled as fraud**, totaling approximately **$1.6M in fraudulent value**. This rate is far above real-world benchmarks (typically <1%) — expected for a synthetic dataset, but it makes fraud patterns much easier to study and visualize.

### 2. Risk Score is the Strongest Fraud Indicator

| Segment | Avg Risk Score |
|:--|:--|
| Non-Fraud | **0.43** |
| Fraud | **0.66** |

Fraudulent transactions have a Risk Score that is **53% higher** than non-fraudulent ones on average. This is the single most discriminative feature in the dataset.

### 3. Failed Transactions Signal Fraud Behavior

| Segment | Avg Failed Txn (7d) |
|:--|:--|
| Non-Fraud | **1.51** |
| Fraud | **3.05** |

Fraudulent accounts show **2x more failed transactions** in the prior 7 days — a strong behavioral pattern indicating repeated unauthorized attempts before a successful fraud event.

### 4. Categorical Features Alone Don't Predict Fraud

Fraud rates are nearly identical (~31.6%–32.7%) across all categories of Transaction Type, Device Type, Location, Merchant Category, Card Type, and Authentication Method. **Individual categorical features have limited standalone predictive power** — multi-feature combinations and behavioral signals are key.

### 5. Transaction Amounts are Right-Skewed

Transaction amounts have a **skewness of 2.0**, meaning most transactions are small ($0–$100) with a long tail of high-value transactions. Monitoring **large outlier transactions** in combination with high Risk Scores can help prioritize investigations.

### 6. Weekend vs Weekday Shows No Significant Difference

The fraud rate on weekdays (~32%) and weekends (~32%) is virtually identical. **Time-of-week is not a meaningful fraud predictor** in this dataset.

---

## Dashboard Architecture

The Power BI dashboard is designed as a **single-page Fraud Overview** with the following components:

```
┌──────────────────────────────────────────────────────────────────┐
│  SLICERS: [Location ▾] [Merchant Category ▾] [Card Type ▾]      │
├──────────┬──────────┬──────────────┬────────────────────────────┤
│  KPI:    │  KPI:    │  KPI:        │  KPI:                      │
│  Total   │  Fraud   │  Fraud       │  Fraud                     │
│  Trans.  │  Users   │  Amount      │  Transactions              │
│  50K     │  8.9K    │  $1.6M       │  16K                       │
├──────────┴──────────┴──────────────┴────────────────────────────┤
│                                                                  │
│  📈 Fraud Trend Over Time          🍩 Fraud vs Non-Fraud        │
│  (Line chart by month)             (Donut chart + % Fraud       │
│  Fraud vs Non-Fraud                 + Avg Fraud Value)          │
│                                                                  │
├─────────────────────────────────┬────────────────────────────────┤
│                                 │                                │
│  📊 Fraud by Device Type        │  📋 Top Fraud Transactions    │
│  (100% Stacked Column)          │  (Table: ID, Amount, Card,    │
│                                 │   Risk Score, Label)          │
│                                 │                                │
└─────────────────────────────────┴────────────────────────────────┘
```

### Visual Components

| Component | Chart Type | Purpose |
|:--|:--|:--|
| **KPI Cards** | Card Visual | At-a-glance metrics: Total Transactions, Fraud Users, Fraud Amount, Fraud Transactions |
| **Fraud Trend** | Line Chart | Monthly fraud vs non-fraud volume over 2023 |
| **Fraud Distribution** | Donut Chart | Visual split of fraud vs non-fraud with % and avg value |
| **Fraud by Device** | 100% Stacked Column | Device-level fraud concentration comparison |
| **Top Transactions** | Table | Drill-down into highest-risk individual transactions |
| **Slicers** | Dropdown Filters | Interactive filtering by Location, Merchant Category, Card Type |

---

## DAX Measures

Key calculated measures used in the Power BI dashboard:

```dax
-- Total Transactions
Total Transactions = COUNTROWS('synthetic_fraud_dataset')

-- Fraud Transactions
Fraud Transactions =
    CALCULATE(
        COUNTROWS('synthetic_fraud_dataset'),
        'synthetic_fraud_dataset'[Fraud_Label] = 1
    )

-- Fraud Rate (%)
% Fraud = DIVIDE([Fraud Transactions], [Total Transactions])

-- Total Fraud Amount
Fraud Amount =
    CALCULATE(
        SUM('synthetic_fraud_dataset'[Transaction_Amount]),
        'synthetic_fraud_dataset'[Fraud_Label] = 1
    )

-- Average Fraud Value per Transaction
AVG Fraud Value = DIVIDE([Fraud Amount], [Fraud Transactions])
```

---

## Tools & Technologies

| Tool | Purpose |
|:--|:--|
| **Power BI Desktop** | Dashboard development, data modeling, DAX measures |
| **DAX** | Calculated measures for KPI cards and dynamic visuals |
| **Power Query** | Data type validation and column formatting |
| **Git / GitHub** | Version control and portfolio hosting |

---

## Project Structure

```
fraud_transaction/
│
├── README.md                        # Project documentation (this file)
├── synthetic_fraud_dataset.csv      # Source dataset (50K transactions)
├── Fraud Dashboard.pbix             # Power BI dashboard file
└── assets/
    ├── dashboard_overview.png       # Full dashboard screenshot
    ├── kpi_closeup.png              # KPI cards row close-up
    ├── fraud_trend.png              # Monthly fraud trend chart
    ├── device_breakdown.png         # Device type breakdown chart
    ├── top_transactions.png         # Top fraud transactions table
    ├── workflow_diagram.png         # Project workflow overview
    └── risk_score_analysis.png      # Fraud predictor comparison chart
```

---

## How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/hansenlawrence/fraud-transaction-dashboard.git
   ```

2. **Open the dashboard**
   - Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
   - Open `Fraud Dashboard.pbix`
   - The dataset is embedded; no additional data connection needed

3. **Explore the data**
   - Use the slicers to filter by Location, Merchant Category, and Card Type
   - Hover over visuals for detailed tooltips
   - Click on chart elements for cross-filtering

---

## Author

**Hansen Lawrence** — Data Analyst

I build BI dashboards that translate raw transaction data into something a fraud analyst can actually act on. This project was a deep dive into Power BI's capability as a monitoring tool — no ML, just clean DAX and intentional visual design.

[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@hansenlawrence)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/hansenlawrence)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hansenlawrence)

---

*Found this useful? A ⭐ on the repo means a lot.*
