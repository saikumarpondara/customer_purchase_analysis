# Customer Purchase Analysis | Excel

## Project Overview

This project analyzes customer purchasing behaviour using Microsoft Excel. The workbook contains an original dataset, a cleaned dataset, pivot-table analysis, and a sheet reserved for a dashboard. It explores purchase revenue across product categories, seasons, customer age groups, gender, shipping types, payment methods, promotional activity, and purchase frequency.

## Business Objective

The objective is to understand customer purchasing patterns and identify areas that can help a retail business improve revenue, product performance, customer engagement, and promotional strategies.

## Tools Used

- Microsoft Excel
- Data cleaning and data preparation
- Excel formulas and calculated columns
- Pivot Tables
- Data summarization and business insights

## Dataset Overview

- **Records analyzed:** 3,900 purchases
- **Original data columns:** 18
- **Cleaned data columns:** 21
- **Main business measure:** Purchase Amount / Revenue (USD)

### Dataset Fields

The workbook includes customer and purchase information such as:

- Customer ID and Age
- Gender and Age Group
- Item Purchased and Category
- Purchase Amount (USD) and Revenue
- Location, Size, Color, and Season
- Review Rating
- Subscription Status and Subscription Flag
- Shipping Type
- Discount Applied and Promo Code Used
- Previous Purchases
- Payment Method
- Frequency of Purchases

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| `original data` | Source customer purchase records |
| `cleaned data` | Prepared dataset with additional analysis fields |
| `Pivot Analysis` | Pivot-table summaries for business analysis |
| `Dashboard` | Dashboard worksheet included in the workbook |
| `Insights & recomendations` | Summary of findings and business recommendations |

## Data Preparation

The cleaned dataset contains two additional fields compared with the original data:

- **Age Group:** Groups customers into Young, Adult, and Senior categories.
- **Revenue:** Used as the revenue measure in the analysis.
- **Subscription Flag:** Numeric representation of subscription status.

The cleaned worksheet contains 3,900 records and no blank cells across its 21 columns.

## Analysis Performed

The Pivot Analysis worksheet summarizes purchase amount and customer counts across several dimensions:

1. **Category Performance:** Total purchase amount by product category.
2. **Customer Demographics:** Purchase amount by age group and gender.
3. **Payment Methods:** Purchase amount by payment method.
4. **Seasonal Performance:** Purchase amount by season.
5. **Shipping Preferences:** Purchase amount by shipping type.
6. **Promotional Activity:** Purchase amount by promo-code usage.
7. **Customer Ratings:** Customer count by review rating.
8. **Purchase History:** Purchase amount by number of previous purchases.

## Key Findings

The following figures are based on the workbook's cleaned data and pivot analysis:

- **Total revenue:** $233,081 across 3,900 purchases.
- **Average purchase value:** Approximately $59.76.
- **Top category:** Clothing generated $104,264, the highest category revenue.
- **Second-highest category:** Accessories generated $74,200.
- **Lowest category revenue:** Outerwear generated $18,524.
- **Seasonal performance:** Fall recorded the highest revenue at $60,018; Summer recorded the lowest at $55,777.
- **Age-group performance:** Adults contributed $109,971, Seniors $88,480, and Young customers $34,630.
- **Gender contribution:** Male customers generated $157,890, while female customers generated $75,191.
- **Shipping type:** Free Shipping recorded the highest purchase amount among shipping types at $40,777.
- **Payment method:** Credit Card recorded the highest purchase amount at $40,310, closely followed by Cash at $40,002.
- **Promotional activity:** Purchases without a promo code generated $133,670, compared with $99,411 for purchases using a promo code.
- **Customer satisfaction:** Average review rating was approximately 3.75 out of 5.

## Business Recommendations

Based on the insights documented in the workbook:

- Maintain appropriate inventory for Clothing, the highest-revenue category.
- Explore targeted promotions and improved product positioning for Outerwear.
- Plan seasonal campaigns to build on Fall performance and improve Summer sales.
- Develop targeted campaigns for Young customers while continuing to serve the Adult segment.
- Review promotional effectiveness and assess whether discounts generate enough incremental sales.
- Continue supporting commonly used payment methods and provide a smooth checkout experience.
- Investigate customer feedback to identify opportunities to improve ratings and satisfaction.
- Use loyalty programs and personalized offers to encourage repeat purchases.

## How to Use the Workbook

1. Download `customer_purchase_analysis(1).xlsx`.
2. Open the workbook in Microsoft Excel.
3. Review `original data` to understand the source records.
4. Review `cleaned data` to inspect the prepared dataset and calculated fields.
5. Explore `Pivot Analysis` to see summarized purchase patterns.
6. Read `Insights & recomendations` for the findings and suggested actions.

## Conclusion

This Excel project demonstrates how customer purchase data can be prepared, summarized, and interpreted to support business decisions. The analysis highlights category performance, seasonal trends, customer demographics, shipping preferences, payment methods, and promotional activity.

## Future Improvements

- Complete an interactive Excel dashboard with KPI cards, charts, and slicers.
- Add deeper customer segmentation and repeat-purchase analysis.
- Compare promotional purchases with non-promotional purchases in more detail.
- Track trends over time if transaction dates become available.
- Extend the analysis using SQL, Python, or Power BI.

## Author

**Pondara Sai Kumar**

Aspiring Data Analyst | Microsoft Excel | Data Cleaning | Pivot Tables | Data Analysis
