# Brazilian E-Commerce Business Intelligence Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Visualization-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Analytics-blue)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Project Overview

This project presents a Business Intelligence dashboard developed using the Brazilian E-Commerce Public Dataset by Olist.

The objective was to transform transactional data into actionable insights about sales performance, product categories, regional revenue, payment behaviour, and customer satisfaction.

The project follows the Business Intelligence lifecycle, including data preparation, data modelling, exploratory analysis, dashboard development, insight communication, and business recommendations.

## Business Objectives

The analysis addresses the following business questions:

- Which product categories generate the highest revenue?
- Which product categories record the highest sales volume?
- Which Brazilian states contribute the most revenue?
- How do customers prefer to pay?
- What is the overall level of customer satisfaction?
- Is delivery time associated with customer satisfaction?

## Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Python
- Pandas and NumPy
- Jupyter Notebook
- Microsoft Excel
- Git and GitHub

## Dataset

**Source:** Brazilian E-Commerce Public Dataset by Olist.

The dataset contains information about:

- Orders
- Customers
- Products
- Sellers
- Payments
- Reviews
- Geolocation

The analysis uses cleaned datasets prepared during the data preparation stage.

## Dashboard Pages

### Page 1 — Executive Summary

Provides a high-level overview of business performance.

**Key Performance Indicators:**

- Total Revenue
- Total Orders
- Total Customers
- Total Sellers
- Average Customer Review Score

**Visualization:**

- Monthly Revenue Trend

### Page 2 — Sales Analysis

Examines product category performance, regional revenue, and customer payment preferences.

**Visualizations:**

- Top 10 Product Categories by Revenue
- Top 10 Product Categories by Units Sold
- Top 10 Revenue by State
- Payment Method Distribution

**Key Findings:**

- Health & Beauty generated the highest category revenue at approximately BRL 1.44 million.
- Watches & Gifts ranked second at approximately BRL 1.31 million.
- Bed, Bath & Table recorded the highest sales volume at approximately 11.1K order-item records.
- Health & Beauty ranked second in sales volume at approximately 9.7K order-item records.
- São Paulo generated the highest state revenue at approximately BRL 5.9 million.
- Credit cards represented approximately 73.92% of payments.

The revenue and units-sold rankings provide complementary perspectives on category performance. Units sold are measured by counting order-item records, with each row treated as one unit.

### Page 3 — Customer Insights

Examines customer satisfaction and its relationship with delivery performance.

**Visualizations:**

- Review Score Distribution
- Average Customer Review Score
- Delivery Time vs Customer Satisfaction

The delivery analysis compares average review scores across delivery-time groups using valid delivery records.

The results indicate that average review scores generally decrease as delivery time increases. This is an observed association and does not establish causation.

## Key Business Insights

### Sales Performance

- Health & Beauty was the highest revenue-generating product category.
- Bed, Bath & Table recorded the highest units sold.
- Revenue and sales-volume rankings differed, showing the importance of examining both measures.
- São Paulo was the leading state by revenue.

### Customer Payment Behaviour

- Credit cards accounted for approximately 73.92% of payments.
- Boleto represented approximately 19.04%.
- Vouchers accounted for approximately 5.56%.

### Customer Satisfaction

- The average customer review score was approximately 4.09 out of 5.
- Five-star reviews represented the largest review group.
- One-star reviews provide an opportunity for further investigation.

### Delivery Performance

Average review scores generally declined across longer delivery-time groups. Other factors, including product quality, seller communication, packaging, and customer expectations, may also influence satisfaction.

## Business Recommendations

- Use both revenue and sales volume when planning category-level inventory.
- Maintain attention on high-revenue categories such as Health & Beauty and Watches & Gifts.
- Monitor demand in high-volume categories such as Bed, Bath & Table.
- Strengthen regional sales strategies while investigating opportunities in lower-performing states.
- Maintain a reliable credit card payment experience while improving alternative payment methods.
- Investigate delivery delays and operational bottlenecks.
- Analyze low-rated reviews alongside seller and delivery information.
- Improve the quality and consistency of delivery records.

## Limitations

- The analysis identifies associations and does not establish causation.
- Customer satisfaction may be influenced by factors beyond delivery performance.
- Records with missing or inconsistent delivery timestamps were excluded from the relevant delivery analysis.
- Units sold represent order-item records rather than verified physical quantities.
- Product performance is analyzed at category level; the dataset does not provide descriptive individual product names for ranking.

## Skills Demonstrated

- Business Intelligence and Reporting
- Data Cleaning and Preparation
- Data Modelling
- Exploratory Data Analysis
- Power Query and DAX
- KPI Development
- Dashboard Design
- Sales and Customer Analytics
- Data Visualization
- Data Storytelling
- Evidence-Based Business Recommendations

## Project Cover

![Brazilian E-Commerce Business Intelligence Dashboard](images/project_cover.png)

## Dashboard Pages

### 1. Executive Summary

![Executive Summary Dashboard](images/dashboard1.png)

### 2. Sales Analysis

![Sales Analysis Dashboard](images/dashboard2.png)

### 3. Customer Insights

![Customer Insights Dashboard](images/dashboard3.png)

## Installation and Reproducibility

Clone the repository:

```bash
git clone https://github.com/deewanjala/Brazilian-Ecommerce-BI-Dashboard.git
cd Brazilian-Ecommerce-BI-Dashboard
```

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Open the notebooks in Jupyter Notebook or Visual Studio Code.

The Power BI report is available in:

`dashboards/Business_Sales_Dashboard.pbix`

Open it using Microsoft Power BI Desktop.

## Key Lessons Learned

- **Data Preparation:** Clean and validate multiple related datasets before building analytical models.
- **Data Modelling:** Establish appropriate table relationships and understand filter propagation in Power BI.
- **DAX:** Develop measures to calculate business KPIs and support interactive analysis.
- **Business Analysis:** Evaluate revenue, sales volume, geographic performance, and customer behaviour using complementary metrics.
- **Data Storytelling:** Translate analytical findings into clear visualizations and actionable business recommendations.
- **Analytical Integrity:** Distinguish observed associations from causal relationships and communicate data limitations.
## Future Improvements

- Publish the dashboard using Power BI Service.
- Add drill-through pages and dynamic tooltips.
- Develop seller performance analytics.
- Extend customer retention and purchasing behaviour analysis.
- Explore predictive customer satisfaction analysis.

## Author

**Diana Wanjala**

BSc Statistics and Information Technology

Data Analytics | Business Intelligence | Applied Statistics

*"Understand the business. Understand the data. Then build the dashboard."*