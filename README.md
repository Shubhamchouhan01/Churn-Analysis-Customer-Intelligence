# Churn-Analysis-Customer-Intelligence
# 📊 Churn Analysis & Customer Intelligence

End-to-end churn analytics project for an OTT subscription platform — built with **SQL + Python** to identify high-risk subscribers, quantify revenue at risk, and turn raw relational data into an actionable retention strategy.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458)
![SQLite](https://img.shields.io/badge/SQLite-database-003B57)
![seaborn](https://img.shields.io/badge/seaborn-visualization-4C72B0)
![status](https://img.shields.io/badge/status-complete-brightgreen)

---

## 🧠 Business Problem

In the hyper-competitive OTT landscape (Netflix, Hotstar, Prime), retention is the difference between growth and decline. This project simulates the role of a Data Analyst tasked with identifying **who** is likely to churn, **why**, and **when**, using a multi-dimensional dataset spanning customer demographics, subscription behavior, and support history.

## 🗂️ Data Architecture

Data lives in a relational **SQLite** database (`customer_churn.db`) with three tables, joined on `customerid`:

| Table | Key Columns |
|---|---|
| `db_customer` | customerid, name, country, state, gender, dob |
| `db_subscription` | customerid, subscription_start_date, plan_type, contract_type, renewal_date, cancellation_date, monthly_charges, cltv, churn_score |
| `db_support` | customerid, complaint_date, escalations, csat_score |

These are extracted via `sqlite3` + `pandas`, cleaned, joined, and exported to [`exported_churn_data.csv`](exported_churn_data.csv) — the final analysis-ready dataset (21 columns).

## 🛠️ Tech Stack

- **Data extraction:** `sqlite3`, `pandas.read_sql`
- **Data cleaning & feature engineering:** `pandas`, `numpy`
- **EDA:** groupby, pivot tables, correlation analysis
- **Visualization:** `matplotlib`, `seaborn`
- **Reporting:** insights translated into an executive-ready presentation

## 🔁 Workflow

1. **Connect** — pull all tables from SQLite into pandas DataFrames
2. **Clean** — rename columns, fix dtypes, standardize categories, impute missing values
3. **Engineer features** — `churn_flag`, `tenure_days`, `churn_risk` tier (Low/Med/High from `churn_score`), de-duplicated complaint counts
4. **Merge** — left-join subscription → customer → support on `customerid`
5. **Analyze** — 20+ KPIs via groupby / pivot tables (churn rate, ARPU, revenue at risk, escalation correlation, etc.)
6. **Visualize** — trend lines, bar charts, correlation heatmaps, pairplots, facet grids
7. **Report** — key insights and action items packaged for a non-technical audience

## 📈 Key Insights

| Metric | Value |
|---|---|
| Overall churn rate | **28.6%** (retention 71.4%) |
| Monthly vs. Annual churn | **55.6% vs. 8.3%** (≈6.7x gap) |
| Average customer tenure | 1,451 days |
| ARPU | ₹18.8 |
| Revenue lost to churn | 74 (18% of total revenue) |
| CLTV lost to churn | 2,047 |
| Highest-churn state | Karnataka |
| Churn spike month | September 2024 |

**Takeaways:**
- Contract structure — not demographics — is the strongest churn driver; monthly subscribers churn far more than annual subscribers.
- Basic-plan churn is high in *volume* but low in *revenue risk*; Standard/Premium retention matters more for revenue.
- Escalations are positively correlated with churn, making support data a useful early-warning signal.

## ✅ Recommended Actions

- Investigate the Karnataka churn spike (pricing, service issues, competitor activity)
- Audit any Basic-plan pricing/policy changes made around September
- Prioritize outreach (email/SMS/call) to High/Med risk customers ranked by CLTV
- Incentivize monthly → annual plan migration to close the 6.7x churn gap

## 📁 Repository Contents

Name - shubham chouhan
Mob No - 7489971214
Email - shubhamchouhan7497@gmail.com
