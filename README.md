# Nykaa – Customer Acquisition & Growth Analytics

An end-to-end marketing analytics project developed using **Microsoft Power BI** to evaluate customer acquisition efficiency, repeat purchase behaviour, and welcome offer performance for Nykaa.

The project analyses **2,000 newly acquired customers** over the period **01 June 2026 – 31 October 2026**, focusing on identifying effective acquisition channels, understanding customer retention patterns, and evaluating the relationship between welcome offers and repeat purchases.

The objective is to transform customer data into actionable business insights that support smarter marketing decisions and sustainable customer growth.

---

## 1. Business Problem

Acquiring new customers is important for e-commerce growth, but acquisition alone does not guarantee long-term business value.

The key business question explored in this project is:

**Are the customers Nykaa acquires actually coming back to make another purchase?**

The analysis investigates:

- Which marketing channels contribute to customer acquisition?
- Which channels attract customers with stronger repeat purchase behaviour?
- How many newly acquired customers place a second order?
- Do welcome discounts encourage customers to purchase again?
- Do higher discounts necessarily result in better repeat purchase behaviour?
- How do purchasing patterns vary across product categories?

## 2. Dashboard Objectives

The dashboard was designed to provide a consolidated view of customer acquisition and repeat purchase performance.

Its objectives are to:

1. Evaluate customer acquisition across marketing channels.
2. Compare acquisition costs and repeat purchase performance.
3. Measure the conversion of first-time buyers into repeat customers.
4. Analyse the relationship between welcome offers and repeat purchases.
5. Identify opportunities to improve customer retention and marketing efficiency.

## 3. Tech Stack

- **Microsoft Power BI** – Interactive dashboard development and data visualization.
- **Power Query** – Data cleaning, transformation, and preparation.
- **DAX** – Measures, calculated metrics, and KPI calculations.
- **Microsoft Excel** – Data handling and preliminary analysis.

## 4. Data Source

The project uses a structured customer-level marketing dataset obtained from an educational YouTube tutorial.

The dataset contains information related to:

- Customer acquisition channels
- First and repeat purchase behaviour
- Order and sales information
- Welcome offer categories
- Product categories
- Marketing acquisition costs

**Dataset Coverage:**
- 2,000 customers
- Analysis period: 01 June 2026 – 31 October 2026
- Five product categories

The raw dataset is not included in this repository.

## 5. Key Features & Analysis

### A. Customer Acquisition Analysis
- Analysed customer distribution across acquisition channels.
- Compared channel-level acquisition performance.
- Evaluated Customer Acquisition Cost (CAC).
- Examined the contribution of different marketing channels.

### B. Repeat Purchase & Retention Analysis
- Measured repeat purchase rate based on customers placing a second order.
- Compared repeat purchase performance across acquisition channels.
- Analysed customer return behaviour during the reporting period.
- Identified differences in repeat purchase patterns.

### C. Welcome Offer Performance
- Compared customer behaviour across different welcome offer groups.
- Analysed no-offer, 20% discount, and 40% discount segments.
- Examined the relationship between discount incentives and repeat purchases.

### D. Product Category Analysis
- Evaluated purchasing patterns across five product categories.
- Compared category-level sales and customer activity.
- Examined product category contributions.

### E. Interactive Dashboard
- KPI cards for key business metrics.
- Interactive slicers and filters.
- Channel-wise and category-wise comparisons.
- Visual analysis of acquisition and repeat purchase behaviour.

## 6. Key Project Metrics

| Metric | Value |
|---|---:|
| New Customers | 2,000 |
| Repeat Customers | 603 |
| Repeat Purchase Rate | 30.15% |
| Total Sales | ₹2.18M |
| Customer Acquisition Cost | ₹298.73 |

*Repeat purchase rate represents the proportion of acquired customers who placed a second order within the defined analysis period.*

## 7. Dashboard Preview

### Report Cover

![Nykaa Report Cover](Screenshots/01_Nykaa_Report_Cover.png)

### Customer Acquisition & Growth Dashboard

![Customer Acquisition Dashboard](Screenshots/02_Customer_Acquisition_Dashboard.png)

### Key Insights & Recommendations

![Key Insights and Recommendations](Screenshots/03_Key_Insights_and_Recommendations.png)

## 8. Key Insights

The analysis highlights the following patterns:

- **Referral:** Approximately 40% repeat purchase rate.
- **Organic:** Approximately 35% repeat purchase rate.
- **Google Ads:** Approximately 21% repeat purchase rate.
- **No Welcome Offer:** Approximately 46% repeat purchase rate.
- **20% Discount:** Approximately 33% repeat purchase rate.
- **40% Discount:** Approximately 17% repeat purchase rate.

These observations suggest that acquisition channels differ in the repeat purchase behaviour of the customers they bring in.

They also indicate that higher welcome discounts do not necessarily correspond to higher repeat purchase rates.

*Percentages are approximate observations from the dashboard and should be verified against the final Power BI measures.*

## 9. Business Impact & Recommendations

Based on the observed patterns, the analysis suggests several areas for business consideration:

**1. Evaluate Acquisition Quality**

Assess marketing channels using both acquisition cost and repeat purchase behaviour instead of focusing only on the number of customers acquired.

**2. Strengthen Promising Acquisition Channels**

Investigate opportunities to improve referral and organic acquisition, which show comparatively stronger repeat purchase rates.

**3. Reassess Welcome Discount Strategies**

Evaluate whether higher discounts are generating meaningful repeat purchases. Consider targeted incentives instead of relying only on larger discounts.

**4. Improve First-to-Second Purchase Conversion**

Explore personalized recommendations, relevant product communication, and post-purchase engagement to encourage customers to return.

**5. Monitor Long-Term Customer Value**

Consider adding customer lifetime value, repeat purchase frequency, and cohort-based retention analysis in future iterations.

**Overall Takeaway:** Customer acquisition should not be measured only by the number of customers gained. Understanding whether those customers return is equally important for sustainable e-commerce growth.

## 10. Project Files

| File | Description |
|---|---|
| `README.md` | Project documentation and analytical findings |
| `Screenshots/` | Dashboard report screenshots |
| `Naykaa.pbix` | Power BI dashboard file |

The raw dataset is not included in this repository.

## 11. Conclusion

This project demonstrates how Power BI can transform customer-level marketing data into meaningful business insights.

By analysing acquisition channels, repeat purchase behaviour, and welcome offer performance, the dashboard provides a practical framework for evaluating marketing effectiveness and identifying opportunities to improve customer retention.

**Sustainable growth comes not just from acquiring customers, but from understanding what makes them come back.**
