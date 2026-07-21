# 📊 Superstore Sales & Customer Analytics Dashboard

An interactive 3-page Power BI dashboard analyzing **9,994 retail transactions** across sales performance, customer behavior, and regional profitability — built to surface actionable insights for business decision-making.

---

## 🔗 Project Files

- [`retail.pbix`](./retail.pbix) — Full Power BI project file (open in Power BI Desktop to explore live)
- Screenshots of all 3 report pages available below and in [`/screenshots`](./screenshots)

---

## 🧠 Overview

This dashboard was built to turn raw retail transaction data into a clear, decision-ready view of business performance. It combines KPI tracking, customer segmentation, and regional analysis into a single, cross-filtered report — allowing stakeholders to drill from a high-level revenue trend down to individual customer behavior and state-level performance in a few clicks.

**Key highlights:**
- 📈 3 fully interactive report pages with synced cross-page filters
- 🧮 Custom DAX measures for RFM (Recency, Frequency, Monetary) customer segmentation
- 🌍 Geo-mapped regional performance with profit margin breakdowns
- 🔄 Data modeled and cleaned end-to-end in Power Query

---

## 🛠️ Tools & Technologies

| Category | Tools |
|---|---|
| Reporting | Power BI Desktop |
| Data Modeling | Power Query, Data Model Relationships |
| Calculations | DAX (Data Analysis Expressions) |
| Data Source | Superstore retail transactions dataset (9,994 records) |

---

## 📄 Page 1 — Sales Overview

![Sales Overview](./screenshots/page1.png)

- KPI cards for **Total Revenue (2.30M)**, **Total Profit (286.40K)**, **Total Orders (5K)**, and **Avg Order Value (458.61)**
- Revenue trend over time (2014–2017) to spot seasonality and demand spikes
- Revenue breakdown by product category (Technology, Furniture, Office Supplies)
- Profit contribution by sub-category, highlighting top and underperforming product lines
- Interactive year-range slider driving all visuals on the page

---

## 📄 Page 2 — Customer Insights

![Customer Insights](./screenshots/page2.png)

- Detailed **RFM (Recency, Frequency, Monetary)** table segmenting every customer
- Custom DAX-driven segmentation into 6 groups: Champions, Loyal Customers, New Customers, Needs Attention, At Risk, and Lost
- Customer distribution by segment (donut chart) for an at-a-glance audience breakdown
- Revenue contribution by segment, showing that **Loyal Customers and Champions drive the majority of revenue** — a key retention insight

---

## 📄 Page 3 — Regional & Product Analysis

![Regional Analysis](./screenshots/page3.png)

- Geo-map of total revenue by U.S. state to identify high-performing markets
- Revenue vs. profit comparison across all four regions (West, East, Central, South)
- Profit margin % by region, surfacing that **Central region has the lowest margin (7.92%)** despite solid revenue — a targeted improvement opportunity
- Revenue vs. profit scatter plot by sub-category to flag high-revenue, low-margin product lines

---

## 💡 Key Business Insights

- Loyal Customers and Champions together generate the largest share of revenue, reinforcing the value of retention-focused strategies over pure acquisition.
- Central region underperforms on profit margin relative to its revenue, pointing to potential pricing or cost inefficiencies worth investigating.
- Certain high-revenue sub-categories generate disproportionately low profit, useful for guiding discounting and inventory decisions.

---

## 🚀 How to Explore

1. Download [`retail.pbix`](./retail.pbix)
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use the year slider and cross-filters to explore the data interactively

---

## 👤 Author

**Abhirami P S**
Data Analyst | Python · SQL · Power BI
[LinkedIn](https://www.linkedin.com/in/abhirami-ps) · [GitHub](https://github.com/ps-abhirami)
