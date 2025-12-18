# Financial Performance Intelligence Dashboard (Excel)

This project delivers a comprehensive **financial performance analysis** using Microsoft Excel, built on a structured **Power Pivot data model**.  
The dashboard analyzes **revenue, cost, profit, and profitability drivers** across **time, products, countries, and customer segments**, enabling data-driven business decision-making.

This solution demonstrates how Excel can be used as a **full analytics and BI tool**, not just a spreadsheet.

---

## 🚀 Key Business Insights

### 1. Revenue & Growth Performance
- Net revenue shows **strong year-over-year growth** from **2013 to 2014**, increasing from **$26.4M to $92.3M**, indicating rapid business expansion.
- Monthly analysis reveals **clear seasonality**, with **Q4 (October–December)** contributing the highest revenue.
- October emerges as the **peak revenue month**, suggesting demand concentration toward year-end.

---

### 2. Segment-Level Profitability
- **Government ($52.5M)** and **Small Business ($42.4M)** segments contribute the **majority of total revenue**.
- The **Enterprise segment shows a negative profit margin (-3.1%)**, despite generating significant revenue — highlighting a **cost inefficiency or pricing issue**.
- **Channel Partners** contribute minimal revenue and may require strategic reassessment.

---

### 3. Product Profitability: Value vs Margin
- **Paseo** generates the **highest absolute profit (~$4.8M)**, making it the strongest volume-driven product.
- **Amarilla delivers the highest profit margin (~15.9%)**, indicating superior cost efficiency despite lower total profit.
- This comparison highlights why **profit margin analysis is as important as revenue analysis**.

---

### 4. Geographic Performance
- **France and Germany** are the **top profit-contributing countries**, indicating strong regional performance.
- **Mexico** lags comparatively, suggesting potential demand, pricing, or cost challenges.
- Country-level insights support **regional strategy optimization**.

---

### 5. Cost & Efficiency Overview
- Total COGS accounts for **~85.8% of revenue**, resulting in an overall **profit margin of 14.23%**.
- Segment and product breakdowns reveal **where margin improvements are possible**.

---

## 📊 Dashboard Components

### KPI Summary
- Total Revenue
- Total COGS
- Total Profit
- Profit %

### Visual Analytics
- Monthly Net Revenue Trend (with trendline)
- Yearly Revenue Growth Comparison
- Profit Contribution by Country
- Product Profitability (Value vs Margin)
- Net Revenue by Customer Segment

### Interactivity
- Slicers for:
  - Segment
  - Country
  - Product
  - Year
- Dynamic filtering across all visuals

---

## 🧠 Data Model & Design

- **Star schema design** using Power Pivot
- Dedicated **Calendar table** with:
  - Date hierarchy (Year → Month → Date)
  - Correct month sorting logic
- Calculated measures for:
  - Revenue
  - Profit
  - Profit %
- Clear separation of **fact and dimension tables** for scalability

---

## 🛠 Tech Stack

- Microsoft Excel
- PivotTables & PivotCharts
- Power Pivot (Data Model)
- Calculated Measures
- Slicers & Time Intelligence
- PDF-based insight reporting

---

## 📁 Repository Structure

```
Financial-Performance-Dashboard_Excel/
│── Financial_Performance_Dashboard.xlsx
│── Insight_Report.pdf
│── screenshots/
│   ├── Dashboard_Screenshot.png
│   ├── PowerPivot_Screenshot.png
└── README.md
```
---

## 📈 Business Impact

This dashboard enables:

- **Finance teams** to identify margin leakage and cost inefficiencies
- **Management** to track growth trends and seasonality
- **Product teams** to balance high-margin vs high-volume products
- **Strategic planning** through region and segment performance insights

Manual financial analysis time is reduced from **hours to seconds** through automation.

---

## ▶️ How to Use

1. Download `Financial_Performance_Dashboard.xlsx`
2. Open in Microsoft Excel (Power Pivot enabled)
3. Use slicers to explore performance by time, product, country, and segment
4. Refer to `Key_Insights.pdf` for executive-level conclusions

---

## 👤 Author

**Indu Devi**  
Aspiring Data Analyst skilled in **Excel analytics, Power BI, SQL, and statistics**.  
Focused on transforming raw financial data into **actionable business insights**.









 
