📦 Amazon India Sales Dashboard (Excel)

A clean, management-ready Excel dashboard that shows Amazon India's sales, profit, products, order status, payments, fulfilment and geographic performance on a single page – designed so a non-technical manager can understand the business at a glance.

Built for the SapphireIQ project brief "Amazon India Dashboard".

Dashboard preview

📌 Business Requirement

Manoj needs a simple, easy-to-understand dashboard to submit to his manager Ravi (non-technical background). It must present Sales, Profit, Products, Orders, Customer Order Status, Payment, Fulfilment and Geographic Performance through simple charts and KPIs.

🎯 What the Dashboard Covers
#	Section	Business question	What is shown
1	Overall Sales & Profit	How is the business performing overall?	Total Sales · Total Profit · Total Orders · Units Sold · Average Order Value · Profit Margin % · Monthly Sales & Profit trend
2	Category & Product	Which products and categories drive the business?	Category-wise Sales, Profit & Units · Top 10 Products by Sales
3	Order Status & Revenue Loss	How many orders are completed vs lost?	Delivered / Shipped / Returned / Cancelled orders · Return Rate % · Cancellation Rate % · Category-wise returns & cancellations
4	Payment, Fulfilment & Geography	Which payment methods, fulfilment channels and states generate business?	Sales & Profit by Payment Method and Fulfilment Method · State-wise Sales, Profit & Orders

Each section also has a "Key Insights" box with plain-English takeaways written by formulas.

📊 Dataset
Item	Detail
Source	Amazon_Sales_Data_India.xlsx
Orders	10,000 (1 Jan 2024 – 30 Aug 2026)
Columns	Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, Ship_State
Coverage	5 categories · 25 products · 10 states · 5 payment methods · 3 fulfilment methods

The data was already clean (no missing values or duplicate Order IDs).

🔍 Key Findings
Total sales ₹15.58 Cr, profit ₹3.32 Cr → 21.3% profit margin across 10,000 orders and 24,926 units (Average Order Value ₹15,579).
Growth: sales for Jan–Aug 2026 are 7.5% higher than the same months of 2025; profit is 9.6% higher.
Electronics & Mobiles drives ~79% of sales, and the top 10 products make up ~91% of sales. Laptop Backpack is the best seller.
Order status: 81.5% delivered · 8.7% shipped · 4.9% returned · 5.0% cancelled.
Revenue lost to returns and cancellations is ₹1.56 Cr (~10% of sales) and earns no profit.
UPI is the most-used payment method (~50% of sales); Amazon FBA handles ~69% of sales.
Maharashtra is the #1 state (₹2.96 Cr); the top 3 states (Maharashtra, Karnataka, Delhi) generate ~49% of sales.
🗂️ Workbook Structure
Sheet	Purpose
Dashboard	One-page management view – KPI cards, 9 charts, insight boxes, definitions.
Analysis	Calculation layer – every figure is a live formula on the data.
Data	Original 10,000-row dataset.
🧰 Excel Techniques Used

SUMIFS · COUNTIFS · INDEX / MATCH · LARGE (auto-ranked Top 10) · EDATE / TEXT (monthly trend) · formula-driven insight text · native Excel charts (line, column, bar, doughnut) · KPI cards with custom number formats (₹ Cr, ₹ L).

🎨 Design Choices (for a non-technical reader)
One page, four sections – matching the four questions in the brief.
Consistent colours: blue = sales, green = profit, orange = returns, red = cancellations.
Big KPI cards, minimal gridlines, short plain-English insights.
Amounts shown in Crore / Lakh (Indian format).
▶️ How to Use
Download Amazon_India_Dashboard.xlsx.
Open in Microsoft Excel and go to the Dashboard sheet.
To refresh with new data, paste new rows into the Data sheet – the dashboard recalculates.
📁 Suggested Repository Structure
├── Amazon_India_Dashboard.xlsx
├── amazon_preview.png
├── data/
│   └── Amazon_Sales_Data_India.xlsx
├── docs/
│   └── Amazon_India_Dashboard_Sapphire_IQ.pdf     # project brief
└── README.md
📝 Definitions
Total Sales = order value of all orders, including returned and cancelled ones (their profit is zero).
Profit Margin % = Total Profit ÷ Total Sales.
Average Order Value = Total Sales ÷ Total Orders.
Return Rate % = Returned orders ÷ Total orders · Cancellation Rate % = Cancelled orders ÷ Total orders.
Revenue Lost = sales value of returned + cancelled orders.
Shipped = dispatched but not yet delivered.
1 Lakh = 1,00,000 · 1 Crore = 1,00,00,000. The latest year (2026) is a partial year.

Output Image:
<img width="1050" height="2706" alt="image" src="https://github.com/user-attachments/assets/d832d01b-d136-42ad-bd4b-27e45cb511fb" />


Project brief by SapphireIQ – Brilliant Minds. Intelligent Solutions.
