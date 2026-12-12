# data-science-week1-assignment

**Organization:** WeIntern Pvt Ltd  
**Week & Objective:** Week 1 — Build disciplined habits in data cleaning, exploratory sales analysis, KPI computation, data visualization, and business reporting using an e-commerce transactional dataset.

---

## Dataset Description
- **Raw Dataset (`data/raw/ecommerce_raw_dataset.csv`):** 60 rows and 11 columns (`Order ID`, `Customer ID`, `Product Name`, `Category`, `Quantity`, `Unit Price`, `Total Amount`, `Order Date`, `Payment Mode`, `Delivery Status`, `City`) covering January–June 2026.
- **Cleaned Dataset (`data/cleaned/ecommerce_cleaned_dataset.csv`):** 59 valid transactional records with 0 missing values and standardized formatting.

---

## Tools & Libraries Used
- **Language:** Python 3
- **Environment:** Google Colab / Jupyter Notebook
- **Libraries:** `pandas`, `matplotlib`, `seaborn`

---

## Key Steps Performed
1. **Data Inspection & Auditing:** Checked row counts, data types, duplicate order IDs (0 found), missing values (10 nulls across 5 columns), and numeric consistency.
2. **Data Cleaning & Validation:**
   - Standardized inconsistent text casing (`delivered` → `Delivered`) and parsed `Order Date` into datetime format.
   - Mapped `Product Name` to canonical categories to fix typos (`Electonic`, `stationary`), product misclassifications, and 2 missing categories.
   - Imputed missing `Customer ID`, `Payment Mode`, and `City` values (2 each) as `Unknown` to retain valid revenue records.
   - Recovered 2 missing `Quantity` entries and 1 zero `Unit Price` (`ORD2029`) from `Total Amount`.
   - Removed 1 invalid negative-quantity cancelled order (`ORD2046`) and recalculated `Total Amount` to resolve an arithmetic mismatch (`ORD2032`).
3. **KPI Computation & Exploratory Analysis:** Calculated core business metrics and analyzed monthly revenue trends, category shares, city performance, and repeat customer behavior.
4. **Visualization & Reporting:** Built bar, line, and pie/donut charts, assembled a 1-page executive dashboard mockup, and documented full findings in `reports/final_report.pdf`.

---

## Major Findings
- **Core KPIs:** Total Revenue reached **₹1,060,508.78** across **59 valid orders** (**163 total units**), yielding an Average Order Value (AOV) of **₹17,974.73**.
- **Category & Product Dominance:** **Electronics** generates **74.8%** of total revenue (**₹792,914.62**), with **Laptop** as the top revenue-generating product.
- **Monthly Sales Trend:** Revenue peaked in **May 2026 (₹300,177.05)**—up 156% from April (₹117,032.92)—followed by **February 2026 (₹252,481.19)**.
- **Regional & Customer Insights:** **Delhi (₹387,250.72; 16 orders)** and **Bengaluru (₹324,038.09)** drive 67% of revenue, while repeat customers (`CUST111` with 6 orders, `CUST119` with 5 orders) anchor order frequency.

---
