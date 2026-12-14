# Business Sales Dashboard Insights

## Executive Summary

The Executive Summary provides a high-level summary of the company's business performance through key performance indicators (KPIs) and monthly revenue trends.

### Key Findings

- The dashboard summarizes Total Revenue, Total Orders, Total Customers, Total Sellers, and Average Customer Review Score.
- Monthly revenue shows a steady upward trend from late 2016 through 2018, indicating business growth over time.
- Revenue fluctuations across months may reflect seasonal purchasing behaviour and marketplace expansion.



## Sales Analysis

The Sales Analysis page examines product category performance, regional revenue distribution and customer payment preferences.

### Product Performance by Revenue

The **Health & Beauty** category generated the highest revenue at approximately **BRL 1.44 million**.

The **Watches & Gifts** category ranked second with approximately **BRL 1.31 million**.

Among the Top 10 categories, **Garden Tools** ranked tenth, generating approximately **BRL 0.58 million**.

### Product Performance by Units Sold

A second ranking compares product categories by the number of order-item records sold.

The leading categories were:

| Product Category | Units Sold (approx.) |
|---|---:|
| Bed, Bath & Table | 11.1K |
| Health & Beauty | 9.7K |
| Sports & Leisure | 8.6K |
| Furniture & Decor | 8.3K |
| Computers & Accessories | 7.8K |
| Housewares | 7.0K |
| Watches & Gifts | 6.0K |
| Telephony | 4.5K |
| Garden Tools | 4.3K |
| Auto | 4.2K |

Bed, Bath & Table led in units sold, while Health & Beauty led in revenue. This demonstrates why sales volume and revenue should be evaluated separately.

The Units Sold measure counts order-item records, with each order-item row treated as one unit.

### Geographic Performance

São Paulo (**SP**) generated the highest revenue at approximately **BRL 5.9 million**, followed by Rio de Janeiro (**RJ**) and Minas Gerais (**MG**).

These findings indicate that revenue is concentrated among a small number of Brazilian states.

### Customer Payment Behaviour

Credit Cards accounted for approximately **73.92%** of payments.

Boleto represented approximately **19.04%**, while Vouchers accounted for approximately **5.56%**.

Credit cards were therefore the dominant payment method in the observed transactions.

### Key Business Insights

- Health & Beauty generated the highest revenue among product categories.
- Bed, Bath & Table recorded the highest units sold.
- Revenue and sales volume rankings differ, providing complementary views of product performance.
- São Paulo was the strongest revenue-generating state.
- Credit cards dominated the payment distribution.
## Customer Satisfaction Analysis: Delivery Time vs. Review Score
**Objective**

To investigate whether delivery time is associated with customer satisfaction.

**Visualization**

A clustered column chart comparing Average Review Score across Delivery Time Groups (valid deliveries only).

**Findings**

The analysis indicates that average customer review scores generally decrease as delivery time increases. Customers who received their orders within shorter delivery periods generally reported higher satisfaction than customers who experienced longer delivery times. This pattern suggests a negative association between delivery time and customer satisfaction.


**Limitation**

Although the analysis demonstrates an association between longer delivery times and lower customer review scores, it does not establish that delivery time alone caused lower satisfaction. Other factors, including product quality, seller communication, packaging, pricing, and customer expectations, may also have influenced customer ratings.



**Business Recommendation**

The company should continue monitoring delivery performance and prioritize reducing delivery delays where operationally feasible. Additionally, low-rated orders should be analyzed alongside customer review comments and seller information to determine whether delivery delays, product quality, or other service factors contributed to customer dissatisfaction.

# Lessons Learned

## Technical Lessons
- Importance of data modeling before visualization.
- Difference between calculated columns and measures.
- Filter propagation affects calculations across related tables.
- Relationships alone do not guarantee correct filter context.
- Visual filters, page filters, and report filters serve different purposes.

## Analytical Lessons
- Correlation does not imply causation.
- Every insight should be supported by evidence.
- Every visualization should answer a business question.
- Business recommendations should be based on analytical findings rather than assumptions.

## Personal Reflection
This project strengthened my understanding that Business Intelligence is not about creating attractive dashboards. It is about understanding the business problem, preparing reliable data, producing trustworthy insights, and communicating recommendations that support decision-making.
