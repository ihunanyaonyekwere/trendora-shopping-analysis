# Trendora Customer Purchase Analysis

![Trendora Header](trendora_header.png)

## Executive Summary

This project analyzes customer purchasing behavior and retail sales performance at Trendora, a fashion retail brand. Using Microsoft Excel, I cleaned and analyzed customer purchase data to identify popular products, seasonal spending patterns, customer demographics, and preferred payment methods.

The analysis recorded a total purchase amount of $233,081, an average customer review rating of 3.75, and 3,900 unique customers. An interactive dashboard was developed to present these findings and support business decision-making.

## Business Context

Trendora is a growing fashion brand serving both online and in-store customers. Management requires a better understanding of customer purchasing behavior to support inventory planning, marketing strategies, and customer experience improvements.

This project uses a sample retail dataset provided by Torillo Academy as part of its Data Analytics certification program.

## Objectives

- Calculate total purchase amount, average review rating, and the number of unique customers.
- Identify the five most frequently purchased products.
- Analyze purchase distribution across customer age groups.
- Evaluate customer spending across different seasons.
- Identify the most frequently used payment methods.

## Data Overview

The dataset contains 3,900 customer purchase records and 17 columns. It includes information about customer demographics, products purchased, purchase amounts, locations, seasons, review ratings, shipping preferences, previous purchases, discounts, and payment methods.

The dataset does not contain specific transaction dates, so the analysis focuses on seasonal patterns rather than monthly or annual trends.

## Data Preview

The image below shows the first 20 records from the original dataset before cleaning and transformation.

![Original Data Preview](data_preview.png)

## Key Findings

- Total customer purchases amounted to $233,081.
- The average customer review rating was 3.75.
- The dataset recorded 3,900 unique customers.
- Blouses, jewelry, and pants were among the most frequently purchased products.
- Customers aged 60–70 recorded the highest purchase frequency.
- Fall generated the highest purchase amount, while summer recorded the lowest.
- Debit cards were the most frequently used payment method.

## Dashboard

![Trendora Customer Purchase Dashboard](trendora_dashboard_Ihunanya%20Onyekwere.png)

The dashboard includes three key performance indicators, four PivotCharts, and an interactive gender slicer that allows users to explore purchasing behavior across customer groups.

## Data Cleaning and Transformation

Before conducting the analysis, I reviewed the original dataset to identify inconsistencies and missing values.

The data preparation process included:

- Reviewing missing and inconsistent entries across the dataset.
- Standardizing gender categories, including Female, Male, and Unknown.
- Standardizing inconsistent payment method labels.
- Replacing non-numeric entries such as "nothing" in the Previous Purchases column with zero.
- Organizing the cleaned dataset into a structured worksheet.
- Creating PivotTables to summarize customer purchases and sales performance.

The original dataset was retained in a separate worksheet for reference.

## Detailed Findings & Analysis

### Key Performance Indicators

| Metric | Result |
| --- | ---: |
| Total Purchase Amount | $233,081.00 |
| Average Review Rating | 3.75 |
| Unique Customers | 3,900 |

The results provide an overview of customer activity, purchase performance, and customer feedback. The average review rating suggests an opportunity to investigate and improve customer satisfaction.

### Top 5 Items Purchased

| Product | Purchase Count |
| --- | ---: |
| Blouse | 171 |
| Jewelry | 171 |
| Pants | 171 |
| Shirt | 169 |
| Dress | 166 |

Blouses, jewelry, and pants recorded 171 purchases each among the products displayed in the dashboard. Shirts and dresses followed closely, indicating relatively balanced demand across these popular products.

The dashboard includes a note regarding tied purchase counts.

### Purchase Distribution by Age Group

| Age Group | Purchase Count |
| --- | ---: |
| 0–9 | 276 |
| 10–19 | 138 |
| 20–29 | 674 |
| 30–39 | 669 |
| 40–49 | 678 |
| 50–59 | 726 |
| 60–70 | 739 |

Customers aged 60–70 recorded the highest purchase count, followed by customers aged 50–59. Purchase activity was relatively consistent across the adult age groups.

The presence of customers in the 0–9 age group should be investigated before using these records for demographic targeting.

### Purchase Amount by Season

| Season | Purchase Amount |
| --- | ---: |
| Fall | $60,018 |
| Spring | $58,679 |
| Summer | $55,777 |
| Winter | $58,607 |

Fall generated the highest purchase amount, while summer recorded the lowest. However, the differences between seasons were relatively small, suggesting that customer spending was fairly balanced across the four seasons.

### Payment Method Breakdown

| Payment Method | Purchase Count | Percentage |
| --- | ---: | ---: |
| Debit Card | 1,406 | 36.1% |
| Cash | 1,008 | 25.8% |
| Credit Card | 874 | 22.4% |
| Bank Transfer | 612 | 15.7% |

Debit cards were the most frequently used payment method, accounting for approximately 36% of purchases. Bank transfers were the least frequently used.

These findings highlight the importance of maintaining reliable card payment options while continuing to accommodate other customer payment preferences.

## Recommendations

- Maintain adequate inventory levels for frequently purchased products such as blouses, jewelry, and pants.
- Consider targeted summer promotions to improve performance during the lowest-spending season.
- Plan inventory and marketing campaigns ahead of the fall season.
- Maintain reliable debit card payment options while supporting alternative payment methods.
- Review customer feedback to identify opportunities to improve product quality and customer experience.
- Validate unusual age-group records before making demographic-based marketing decisions.

## Tools Used

- Microsoft Excel
- Data Cleaning and Transformation
- Excel Formulas
- PivotTables
- PivotCharts
- Slicers
- Interactive Dashboard Design

## Conclusion

This analysis provides insights into Trendora's customer purchasing behavior, product demand, seasonal spending, and payment preferences.

The findings can support inventory planning, marketing decisions, and customer experience improvements. The interactive Excel dashboard allows users to explore key business metrics and purchasing patterns in a clear and organized format.

Through this project, I applied practical data cleaning, analysis, visualization, and business reporting skills to a retail business scenario.

---

**Author:** Ihunanya Onyekwere

**Project:** Torillo Academy – Data Analytics Certification

**Tool:** Microsoft Excel
