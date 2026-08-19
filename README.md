# Sales & Customer Funnel Report – Power BI Dashboard

## 1. Dashboard Overview

The **Sales & Customer Funnel Report** is an interactive Power BI dashboard designed to provide a comprehensive view of Shopify sales performance, customer behavior, retention, payment methods, geographic performance, and product-level revenue.

The dashboard brings multiple business KPIs and visualizations together in a single screen, allowing management and business teams to quickly understand **how much the business is selling, who the customers are, where sales are coming from, what products generate revenue, how customers behave over time, and which areas require attention**.

<img width="869" height="514" alt="Shopify Sales Dashboard" src="https://github.com/user-attachments/assets/94260bb3-31ef-42ae-8ea1-b9ec999349ff" />

<img width="857" height="504" alt="Drilldown Detail Tab" src="https://github.com/user-attachments/assets/0bea39fc-83b5-4c69-bac7-ef1d41217f17" />


The report is divided into several analytical sections:

* Transaction Performance
* Customer Behavior
* Retention & Value KPIs
* Sales Trends Over Time
* Geographic Sales Performance
* Payment Method Analysis
* Product Type Performance
* Navigation and Filters

The dashboard is particularly useful for sales managers, e-commerce teams, marketing teams, and business decision-makers who need to monitor Shopify performance and identify opportunities for growth.

---

# 2. Goal of the Dashboard

The primary goal of this dashboard is to transform Shopify transaction data into **actionable business insights**.

Instead of analyzing thousands of individual transactions, the dashboard summarizes the data into important KPIs and visualizations that answer questions such as:

* How much revenue has been generated?
* How many products have been sold?
* What is the average order value?
* How many customers have purchased?
* How many customers are repeat customers?
* How frequently do customers purchase?
* What is the customer lifetime value?
* How are sales changing over time?
* Which states and cities generate the highest sales?
* Which payment methods are most popular?
* Which product categories contribute the most revenue?
* Where are the biggest opportunities for customer retention and revenue growth?

The overall objective is to support **data-driven decision-making and improve sales and customer performance**.

---

# 3. Business Problem

A Shopify business can generate a large amount of transactional data, but raw transaction data alone does not provide an immediate understanding of business performance.

Several problems can occur when the data is not effectively visualized:

### 3.1 Lack of a centralized performance view

Sales, customers, products, payment methods, and geographic information may exist in separate datasets or reports. This makes it difficult for decision-makers to obtain a complete picture of the business.

### 3.2 Difficulty identifying customer behavior

Total sales do not explain whether revenue comes from new customers or loyal customers. Businesses need to understand repeat purchasing behavior, purchase frequency, and customer lifetime value.

### 3.3 Limited visibility into sales trends

A single total-sales number cannot reveal whether sales are increasing, decreasing, or fluctuating over time.

### 3.4 Difficulty identifying high-performing locations

Geographic differences in sales can reveal where customers are concentrated and where additional marketing or expansion opportunities exist.

### 3.5 Unclear product contribution

Some product categories may generate substantially more revenue than others. Without product-level analysis, businesses may not know which products deserve greater marketing attention or inventory investment.

### 3.6 Payment method dependency

Understanding payment-method usage is important for optimizing the checkout experience and identifying customer preferences.

---

# 4. Dashboard Solution

The Power BI dashboard solves these problems by combining **KPI cards, trend charts, geographic maps, bar charts, donut charts, and interactive filters**.

The solution provides a high-level executive summary while also allowing users to drill into different dimensions of the business.

The dashboard follows a logical flow:

**Overall Sales → Customer Behavior → Customer Value → Sales Trends → Geography → Payment Methods → Products**

This makes it possible to move from a general understanding of business performance to more detailed operational insights.

---

# 5. Key KPI Analysis

The top section contains several KPI cards that summarize the most important business metrics.

## 5.1 Net Sales – $4,180,874

The dashboard reports approximately **$4.18 million in net sales**.

This is the primary revenue KPI and provides an overall measure of the business's financial performance.

A sales value above $4 million indicates a substantial revenue base. However, revenue should not be analyzed independently. It should be considered together with customer count, average order value, repeat-customer rate, and product performance.

**Business insight:**
The business has generated significant revenue, providing a strong base for further analysis of customer profitability and sales growth.

---

## 5.2 Total Quantity – 7,534

The dashboard shows **7,534 units/items sold**.

This metric measures sales volume rather than monetary value.

When combined with net sales, it helps explain whether revenue is being generated through high sales volume, high-priced products, or a combination of both.

**Business insight:**
The business has a healthy transaction volume, and comparing quantity with revenue can help management identify whether the product mix is weighted toward high-value or low-value products.

---

## 5.3 Net Average Order Value – $562.60

The **Net Average Order Value (AOV)** is approximately **$562.60**.

AOV indicates how much revenue is generated, on average, per order.

A relatively high AOV can indicate that customers purchase multiple products per order or that the business sells relatively high-value products.

**Business opportunity:**
The company can potentially increase revenue further by encouraging customers to add additional products through:

* Product bundles
* Cross-selling
* Upselling
* Volume discounts
* Free-shipping thresholds
* Recommended products

---

# 6. Customer Behavior Analysis

The second KPI row focuses on the customer base.

## 6.1 Total Customers – 4,431

The dashboard identifies **4,431 customers**.

This metric provides the size of the customer base represented in the report.

The number becomes more meaningful when compared with total sales and repeat customers.

---

## 6.2 Single-Order Customers – 2,392

There are approximately **2,392 customers who placed a single order**.

This represents a significant portion of the customer base.

This is an important area for business improvement because customers who have purchased once already have some familiarity with the brand.

**Business insight:**
A large single-order customer segment represents a potential retention opportunity. Targeted email campaigns, personalized offers, loyalty programs, and post-purchase engagement could encourage these customers to make another purchase.

---

## 6.3 Repeat Customers – 2,039

The dashboard shows **2,039 repeat customers**.

This is a strong indicator of customer loyalty.

Based on the displayed customer counts, repeat customers represent roughly **46% of the total customer base**, while single-order customers account for roughly **54%**.

**Business insight:**
The customer base is relatively balanced between one-time and repeat purchasers. Increasing the proportion of repeat customers could have a significant impact on long-term revenue.

---

# 7. Retention and Customer Value KPIs

The third KPI row provides metrics related to customer lifetime value and purchasing behavior.

## 7.1 Customer Lifetime Value – $943.60

The reported **Lifetime Value (LTV)** is approximately **$943.60**.

Customer lifetime value estimates the revenue generated by a customer over the relationship with the business.

This metric is particularly useful for marketing decisions because it helps determine how much the business can reasonably invest in customer acquisition and retention.

**Business insight:**
The relatively high lifetime value compared with the average order value suggests that repeat purchasing plays an important role in customer revenue.

---

## 7.2 Repeat Rate – 0.46

The dashboard shows a **repeat rate of 0.46**, or approximately **46%**.

This indicates that nearly half of the customer base has made more than one purchase.

**Business insight:**
Customer retention appears to be an important contributor to the business. Improving the repeat rate even moderately could generate meaningful incremental revenue without requiring the company to acquire an entirely new customer.

---

## 7.3 Purchase Frequency – 1.68

The purchase frequency is approximately **1.68**.

This indicates that customers make purchases more than once on average within the measured customer population.

The metric complements the repeat rate and LTV by showing how frequently customers engage in purchasing.

**Business opportunity:**
The business can attempt to increase purchase frequency through replenishment reminders, personalized recommendations, seasonal promotions, loyalty rewards, and targeted remarketing.

---

# 8. Net Sales Trend Over Time

The upper-right visualization displays **Net Sales Trends Over Time**.

The line/area chart shows sales values across the displayed time periods.

The trend demonstrates that sales are not completely constant. There are noticeable increases and decreases from one period to another.

The chart includes peaks around periods such as **20, 22, and 24**, while lower points appear around periods such as **18, 21, and 23**.

The highest visible value is approximately **$0.68M**, while several periods fall closer to the **$0.53M–$0.54M** range.

### Insights

1. **Sales fluctuate over time.**
   Revenue is not evenly distributed across the periods.

2. **There are identifiable peak periods.**
   The peaks provide opportunities to investigate whether promotions, seasonality, product launches, or customer campaigns contributed to increased sales.

3. **Lower periods should be investigated.**
   Understanding why sales declined during lower-performing periods can help management reduce future fluctuations.

4. **Sales forecasting can be improved.**
   Historical patterns can eventually be used to develop forecasting models and sales targets.

**Recommended action:**
Compare the sales trend against marketing campaigns, discounts, product launches, holidays, and inventory availability to determine the causes of the peaks and declines.

---

# 9. Daily/Periodic Sales Volume Chart

Below the trend chart is a blue column chart showing sales performance across another time dimension.

The chart indicates that sales volume increases significantly around the middle of the displayed period and then gradually decreases.

There is a noticeable concentration of higher sales around approximately periods **9–17**, with some of the tallest bars occurring around **10–14**.

### Insights

* Sales are concentrated in specific periods rather than evenly distributed.
* The middle section represents a strong sales window.
* The declining pattern after the peak may indicate seasonality, reduced demand, or the end of a campaign.
* Understanding these fluctuations can help optimize inventory and marketing schedules.

This chart complements the trend chart because it makes the magnitude of individual periods easier to compare.

---

# 10. Geographic Sales Analysis

The lower-left section contains a map titled **Province & Cities by Net Sales**.

This section provides two geographic perspectives:

1. A U.S. state-level sales map.
2. A city-level map showing sales locations.

The state map uses different shades of green to represent sales performance.

The city map displays numerous sales locations distributed throughout the United States.

### Insights

The geographic visualization indicates that the business has a **broad customer footprint across the United States**, rather than relying on a single geographic market.

The city-level map also demonstrates that customers are distributed across many locations.

### Business value

Geographic analysis can help answer:

* Which states generate the most revenue?
* Which cities have the highest customer concentration?
* Where should marketing campaigns be concentrated?
* Which regions may require additional logistics capacity?
* Where are there potential expansion opportunities?

The geographic view can be particularly valuable for regional marketing and inventory planning.

---

# 11. City-Level Sales Ranking

Next to the geographic map is a horizontal bar chart ranking cities by net sales.

The visible ranking includes cities such as:

* Washington
* Houston
* New York
* El Paso
* Dallas
* Miami
* Los Angeles
* Charlotte
* Sacramento
* Atlanta
* Kansas City
* Austin
* Springfield
* Phoenix
* Orlando
* Pittsburgh
* Oklahoma
* San Antonio
* Chicago
* Jacksonville
* Richmond
* Minneapolis

The exact values should be interpreted from the interactive Power BI report because the screenshot provides only approximate visual scale.

### Insights

The city ranking makes it easier to identify the strongest metropolitan markets.

Rather than relying only on the geographic map, the ranking provides a direct comparison between cities.

**Business opportunity:**
High-performing cities can receive targeted advertising, localized promotions, and stronger inventory availability.

Lower-performing cities can be investigated to determine whether the issue is lack of awareness, limited product availability, logistics, pricing, or simply lower market demand.

---

# 12. Payment Method Analysis

The donut chart in the middle-right section shows **Net Sales by Payment Method**.

The payment methods shown include:

* Shopify Payments
* PayPal
* Gift Card
* Amazon Payments
* Manual

The largest segment is **Shopify Payments**, representing approximately **58.45%** of net sales.

Other visible segments include approximately **17.92%** and **16.29%**, with smaller contributions from the remaining payment methods.

### Insights

### Shopify Payments dominates

More than half of the revenue is generated through Shopify Payments.

This indicates that Shopify's integrated payment infrastructure is the dominant payment channel for customers.

### Alternative payment methods remain important

PayPal and other methods collectively account for a meaningful share of revenue.

This means maintaining multiple payment options is beneficial because different customers may have different payment preferences.

### Business opportunity

The company should continue monitoring payment-method performance for:

* Conversion rates
* Transaction fees
* Failed payments
* Refunds
* Customer preferences

The objective should not simply be to maximize the share of one payment method but to provide a convenient and reliable checkout experience.

---

# 13. Net Sales by Product Type

The bottom-right chart presents **Net Sales by Product Type**.

This visualization uses green bars to compare the revenue generated by different product categories.

The chart indicates that some product types contribute substantially more revenue than others.

The leading category appears to generate approximately **$1.5M**, followed by another category around **$0.9M**. Several other categories contribute smaller amounts.

### Insights

### Strong concentration in top products

The largest product categories contribute a significant portion of total sales.

This means product mix is an important driver of overall business performance.

### Lower-performing categories

Several product categories generate relatively small revenue values.

These categories should not necessarily be discontinued immediately. Instead, management should investigate:

* Demand
* Pricing
* Inventory availability
* Product quality
* Marketing exposure
* Customer reviews
* Profit margins

### Inventory implications

High-performing products should receive careful inventory planning to avoid stockouts.

At the same time, slow-moving products may require promotional campaigns, bundling, discounts, or assortment optimization.

---

# 14. Navigation and Filters

The left side of the dashboard contains the **Navigation & Filters** panel.

The dashboard includes:

### Shopify Analysis

This is the primary analytical view.

### Details

A separate navigation option appears to provide more detailed analysis.

### Select Measure

The current measure shown is **Net Sales**.

This allows users to change the metric being analyzed.

### Gateway

The gateway filter is currently set to **All**.

This allows users to analyze performance by payment gateway.

### Province

The province filter is currently set to **All**.

Users can select a particular state/province to analyze regional performance.

### Business value of filters

These controls make the dashboard interactive rather than static.

For example, a manager could select a specific province and then examine:

* Net sales
* Customer behavior
* Product performance
* Payment methods
* Geographic trends

for that selected region.

---

# 15. Cross-Chart Insights

One of the biggest strengths of the dashboard is that individual charts can be combined to generate deeper insights.

## 15.1 Revenue and customer retention

The business generates approximately **$4.18M in net sales**, while repeat customers account for around **2,039 of 4,431 customers**.

This suggests that customer retention is an important contributor to revenue.

The company should therefore focus not only on acquiring new customers but also on increasing the number of customers who make a second and third purchase.

---

## 15.2 Average order value and lifetime value

The average order value is approximately **$562.60**, while customer lifetime value is approximately **$943.60**.

This indicates that customer value extends beyond a single transaction.

Increasing repeat purchases could therefore have a meaningful impact on customer lifetime revenue.

---

## 15.3 Product performance and customer value

The product chart identifies high-revenue product categories.

These products can be used as entry points for:

* Cross-selling
* Upselling
* Bundling
* Loyalty programs
* Personalized recommendations

For example, customers buying a high-performing product can be targeted with complementary products.

---

## 15.4 Geographic concentration and marketing

The city ranking and map show that sales are distributed across many U.S. locations.

High-performing cities can be prioritized for regional campaigns, while underperforming areas can be tested with localized marketing.

---

## 15.5 Sales peaks and operational planning

The time-series charts reveal clear sales fluctuations.

The business can use these patterns to plan:

* Inventory
* Staffing
* Advertising budgets
* Promotions
* Logistics
* Customer support capacity

before expected high-demand periods.

---

# 16. Key Business Insights

Based on the dashboard, the major insights are:

### Insight 1 – Strong overall revenue

Net sales of approximately **$4.18M** indicate a substantial sales base.

### Insight 2 – Customer retention is significant

Approximately **46% of customers are repeat customers**, showing meaningful customer loyalty.

### Insight 3 – Large opportunity among one-time buyers

Approximately **2,392 customers have made only one order**. Converting even a portion of these customers into repeat buyers could create significant additional revenue.

### Insight 4 – High average order value

An AOV of approximately **$562.60** indicates that customers are generating considerable revenue per order.

### Insight 5 – Customer lifetime value is strong

An LTV of approximately **$943.60** indicates that customer relationships have considerable economic value.

### Insight 6 – Sales are uneven over time

The trend charts show noticeable peaks and declines. Understanding the causes of these changes could improve forecasting and planning.

### Insight 7 – Sales are geographically distributed

The maps indicate a broad U.S. customer footprint, creating opportunities for regional targeting and expansion.

### Insight 8 – Shopify Payments is the dominant payment channel

Shopify Payments accounts for approximately **58% of sales**, making it the primary payment method.

### Insight 9 – Product mix is concentrated

A small number of product categories appear to contribute significantly more revenue than others. These products deserve particular attention for inventory and marketing.

---

# 17. Recommended Business Actions

Based on the dashboard insights, the following actions could be considered.

## Customer Retention

Develop campaigns specifically for the **2,392 single-order customers**.

Potential strategies include:

* Second-purchase discounts
* Personalized email campaigns
* Loyalty points
* Product recommendations
* Limited-time offers
* Post-purchase engagement

## Increase Purchase Frequency

Since purchase frequency is approximately **1.68**, the business can attempt to increase the number of purchases per customer.

Strategies could include:

* Subscription models
* Replenishment reminders
* Cross-selling
* Personalized recommendations
* Loyalty incentives

## Increase Average Order Value

With an AOV of approximately **$562.60**, the business can further improve revenue through:

* Product bundles
* Premium product upgrades
* Cross-selling
* Volume-based promotions
* Free-shipping thresholds

## Optimize Product Portfolio

Focus inventory and marketing investment on the highest-revenue product categories while reviewing the profitability and demand of lower-performing categories.

## Regional Marketing

Use the city and state analysis to create targeted regional campaigns.

High-performing cities can receive more advertising investment, while underperforming regions can be tested with localized offers.

## Sales Forecasting

Use the historical trend patterns to establish expected sales ranges for future periods.

This can improve inventory planning and reduce the risk of stockouts during high-demand periods.

---

# 18. Suggested KPIs for Future Versions

The dashboard could be enhanced further by adding:

* Gross Profit
* Profit Margin
* Customer Acquisition Cost (CAC)
* Customer Retention Rate
* Churn Rate
* Conversion Rate
* Orders per Customer
* Revenue per Customer
* Revenue by New vs. Repeat Customers
* Discount Amount
* Refund Rate
* Return Rate
* Product Profitability
* Year-over-Year Growth
* Month-over-Month Growth

These metrics would allow the dashboard to move from primarily **sales reporting** toward a more comprehensive **profitability and customer intelligence dashboard**.

---

# 19. Overall Conclusion

The **Sales & Customer Funnel Report** provides a strong executive-level overview of Shopify business performance.

The dashboard shows approximately **$4.18 million in net sales, 7,534 units sold, 4,431 customers, a $562.60 average order value, $943.60 customer lifetime value, a 46% repeat rate, and a purchase frequency of 1.68**.

The most important business opportunity is customer retention. The business already has a substantial repeat-customer base, but the large number of single-order customers represents a significant opportunity for additional revenue.

The dashboard also demonstrates that sales performance varies over time, is geographically distributed across the United States, is heavily supported by Shopify Payments, and is driven disproportionately by certain product categories.

Overall, the Power BI report converts transactional Shopify data into a **decision-support system**. It enables management to move beyond simply asking *"How much did we sell?"* and instead answer more strategic questions such as:

**"Who are our customers, where are they located, what are they buying, how often are they returning, which products drive revenue, and where should we focus our next growth initiative?"**

That makes the dashboard valuable not only for monitoring historical performance but also for **customer retention, sales optimization, marketing strategy, inventory planning, and future business growth**.



# 20. Tech Stack: 

The dashboard was built using the following tools and technologies:

• 📊 Power BI Desktop – Main data visualization platform used for report creation.

• 📂 Power Query – Data transformation and cleaning layer for reshaping and preparing the data.

• 🧠 DAX (Data Analysis Expressions) – Used for calculated measures, dynamic visuals, and conditional logic.

• 📝 Data Modeling – Relationships established among tables to enable cross-filtering and aggregation.

• 📁 File Format – .pbix for development and .png for dashboard previews.
