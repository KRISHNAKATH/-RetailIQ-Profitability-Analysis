# RetailIQ: Business Intelligence & Profitability Analysis

An end-to-end data analytics and business intelligence project built using **Python (Pandas)**, **SQL (SQLite)**, and **Power BI** to uncover retail sales trends, regional performance, and product-level profit drivers across **5,009 orders** (9,994 line items) from 2014 to 2017.

---

## Dashboard Previews

### 1. Executive Sales & Profitability Overview
<img width="1163" height="653" alt="Screenshot 2026-12-17 085946" src="https://github.com/user-attachments/assets/947b9669-fbf3-4e96-992a-ad0656d36fc5" />


### 2. Product Loss & Discount Impact Analysis
<img width="1171" height="652" alt="Screenshot 2026-12-17 085957" src="https://github.com/user-attachments/assets/099e026d-b75f-48ac-a311-53feb74763ed" />

---

## Business Problem
While overall retail revenue reached **\$2.30M** with a **\$286K** net profit (**12.47% profit margin**), several high-revenue product lines and promotional discount tiers were silently eroding company profitability. This project builds an automated data pipeline and interactive BI dashboard to pinpoint where losses occur and recommend margin-recovery actions.

---

## Tech Stack & Data Pipeline

1. **Data Cleaning & Feature Engineering (`Python / Pandas`)**
   - Standardized column schemas, removed duplicate records, and validated `Order_Date` and `Ship_Date` timelines.
   - Engineered analytical features including `Profit_Margin_%`, `Shipping_Days`, and `Order_Year`.
2. **Structured Querying (`SQL / SQLite`)**
   - Loaded the cleaned dataset into a local SQLite database (`retail_iq.db`) directly within the analysis notebook to run structured SQL queries on loss-making sub-categories, discount tiers, and regional margins.
3. **Data Modeling & Visualization (`Power BI / DAX`)**
   - Built a dedicated, chronologically sorted `Date Table` linked to `Order_Date`.
   - Created dynamic DAX measures (`Total Sales`, `Total Profit`, `Profit Margin %`, `Total Orders`, and `Loss-Making Orders`) powering a 2-page interactive dashboard.

---

## Key Business Insights

- **High-Revenue "Profit Traps":** Despite generating **\$206,965.53** in sales, **Tables** lost **-\$17,725.48 (-8.56% margin)**, followed by **Bookcases (-\$3,472.56)** and **Supplies (-\$1,189.10)**.
- **Discount Threshold Danger Zone:**
  - **0% Discount (4,798 orders):** Generated **\$320,987.60** in profit.
  - **1–20% Discount (3,803 orders):** Remained profitable at **\$100,785.47**.
  - **>20% Discount (1,393 orders):** Caused severe losses totaling **-\$135,376.06**.
- **Actionable Recommendation:** Capping promotional discounts at **20%** on Furniture sub-categories (`Tables` and `Bookcases`) can recover over **\$21,000** in direct product losses without sacrificing core revenue volume.

---

## Repository Structure

```text
RetailIQ-Profitability-Analysis/
├── data/
│   ├── raw_superstore.csv           # Original retail sales dataset
│   └── cleaned_retail_data.csv      # Cleaned & feature-engineered dataset
├── notebooks/
│   └── 01_data_cleaning_eda.ipynb   # End-to-end Python cleaning, feature engineering & SQLite queries
├── powerbi/
│   └── RetailIQ_Dashboard.pbix      # Interactive Power BI report file
├── images/
│   ├── executive_overview.png       # Screenshot of Page 1
│   └── profitability_analysis.png   # Screenshot of Page 2
└── README.md                        # Project documentation & key findings
```

---

## How to Run This Project
1. **Python & SQL Pipeline:** Open `notebooks/01_data_cleaning_eda.ipynb` in Jupyter Notebook or VS Code and run all cells to clean the raw data, generate `cleaned_retail_data.csv`, populate `retail_iq.db`, and execute the SQLite business queries.
2. **Power BI Dashboard:** Open `powerbi/RetailIQ_Dashboard.pbix` in **Power BI Desktop** to explore the interactive slicers (`Year`, `Category`) and drill down into product-level margins.
