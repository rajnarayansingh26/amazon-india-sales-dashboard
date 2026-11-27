# **Amazon India Sales Dashboard**

**Student:** Raj Narayan Singh
**Tool used:** Microsoft Excel

## **1. Project Overview**

The objective of this project is to develop an interactive Amazon India Sales Dashboard to analyze business performance and support management decision-making. The dashboard is designed for Manoj to present to his manager, Ravi, who has a non-technical background. It provides insights into sales, profit, products, orders, payment methods, fulfilment and geographic performance.

## **2. Dataset**

- **Dataset:** Amazon India Order Dataset
- **Total Rows:** 10,000
- **Total Columns:** 13
- **Date Range:** 1 January 2024 – 30 August 2026

**Dataset columns:**

1. Order_ID
2. Order_Date
3. Category
4. Product
5. Quantity
6. Unit_Price_INR
7. Discount_Pct
8. Total_Sales_INR
9. Profit_INR
10. Payment_Method
11. Fulfillment
12. Order_Status
13. Ship_State

**Four major requirements from the project brief:**

1. Overall Sales & Profit Performance.
2. Category & Product Performance.
3. Order Status & Revenue Loss.
4. Payment, Fulfilment & Geographic Performance.

## **3. Data Preparation**

**Checks performed:**

- Missing values: 0
- Duplicate records: 0
- Duplicate Order IDs: 0
- Verified numerical and date data types.
- Checked sales, profit and quantity fields.

**Fields and summaries created:**

- Month-Year for monthly trend analysis.
- Category-wise Sales and Profit.
- Product-wise Sales Ranking.
- Order Status Summary.
- Payment Method Summary.
- Fulfilment Summary.
- State-wise Sales, Profit and Orders.

**Treatment of cancelled and returned orders:**

Cancelled and returned orders were retained and classified separately using Order_Status. Both were included in order-status analysis. Their recorded sales values were retained, but actual refunds or recovered revenue could not be calculated because the dataset does not contain refund information.

## **4. KPI Definitions**

| KPI                 | Formula                                 | Result           |
| ------------------- | --------------------------------------- | ---------------- |
| Total Sales         | SUM(Total_Sales_INR)                    | ₹15,57,89,893.89 |
| Total Profit        | SUM(Profit_INR)                         | ₹3,31,67,008.49  |
| Total Orders        | COUNT(Order_ID)                         | 10,000           |
| Units Sold          | SUM(Quantity)                           | 24,926           |
| Average Order Value | Total Sales / Total Orders              | ₹15,578.99       |
| Profit Margin %     | (Profit / Sales) × 100                  | 21.29%           |
| Return Rate %       | (Returned Orders / Total Orders) × 100  | 4.85%            |
| Cancellation Rate % | (Cancelled Orders / Total Orders) × 100 | 5.00%            |

## **5. Dashboard Preview**

The Excel dashboard contains the following sheets:

1. Executive Dashboard – Overall sales, profit and business performance.
2. Category & Products – Category-wise performance and top 10 products.
3. Order Status & Loss – Delivered, shipped, returned and cancelled orders.
4. Payment Fulfillment Geo – Payment, fulfilment and geographic analysis.
5. Data – Original dataset containing 10,000 records.
6. Read Me – Dashboard instructions and KPI definitions.

**Dashboard Screenshot:** `screenshots/dashboard.png`

## **6. Key Findings**

1. **Electronics & Mobiles:** Generated approximately ₹12.36 crore in sales, contributing 79.32% of total sales.
2. **Geographic Performance:** Maharashtra generated approximately ₹2.96 crore in sales, with 1,840 orders and ₹63.02 lakh in profit.
3. **Payment Method:** UPI generated approximately ₹7.85 crore in sales, accounting for 50.40% of total sales.
4. **Fulfilment:** Amazon FBA handled 7,054 orders and contributed approximately 69.02% of total sales.
5. **Order Status:** 485 orders were returned and 500 were cancelled, representing 9.85% of total orders.
6. **Monthly Performance:** July 2026 recorded the highest monthly sales of approximately ₹64.44 lakh.

## **7. Recommendations**

1. Focus on Electronics & Mobiles because it contributes 79.32% of total sales. Maintain product availability and improve customer satisfaction.
2. Reduce returns and cancellations by investigating their causes, especially in high-volume categories.
3. Strengthen marketing and fulfilment strategies in Maharashtra, Karnataka and Delhi.
4. Continue supporting UPI transactions because UPI contributes more than half of total sales.
5. Monitor Amazon FBA performance to maintain fulfilment efficiency and customer satisfaction.

## **8. How to Use the Dashboard**

- **Executive Dashboard:** View overall business KPIs and monthly sales and profit trends.
- **Category & Products:** Compare category-wise sales, profit, units sold and top 10 products.
- **Order Status & Loss:** Monitor delivered, shipped, returned and cancelled orders.
- **Payment Fulfillment Geo:** Analyze payment methods, fulfilment methods and state-wise performance.
- **Data:** View the original order records.
- **Read Me:** Refer to KPI definitions and dashboard instructions.

The workbook provides pre-aggregated summaries and charts. Interactive slicers and automated live data connections are not currently included.

## **9. Limitations**

1. Customer IDs are unavailable, so customer-level and repeat-purchase analysis cannot be performed.
2. Refund amounts are unavailable, so actual financial losses from returns cannot be calculated.
3. Cost breakdowns are unavailable, limiting detailed expense analysis.
4. Delivery dates are unavailable, preventing delivery-time analysis.
5. Recorded sales should not automatically be interpreted as collected or net revenue.
6. The dataset ends on 30 August 2026.
7. Interactive slicers and automated live data connections are not currently implemented.
