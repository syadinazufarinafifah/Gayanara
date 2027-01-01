# Gayanara: RFM, Retention & Customer Satisfaction Analysis

![Gambar 5](gambar%205.png)

# Table Of Content

1. [Business Understanding](#business-understanding)
2. [Data Source](#data-source)
3. [Cloud Environment & Tech Stack](#cloud-environment--tech-stack)
4. [Data Cleaning](#data-cleaning)
5. [Analysis Method & Feature Engineering](#analysis-method--feature-engineering)
6. [Dashboard](#dashboard)
7. [Key Findings](#key-findings)
8. [Insight & Recommendation](#insight--business-recommendation) 

# Business Understanding

### Business Background

Gayanara Fashion Store is a fictional multi-brand online fashion retailer offering a variety of products, including jackets, dresses, shirts, T-shirts, pants, and accessories from different brands. The store serves customers with diverse fashion preferences through an online shopping platform, supported by courier services for product delivery.

To enhance the shopping experience, Gayanara provides a customer review and rating feature, allowing buyers to share feedback on their purchases. As its customer base grows, the business aims to better understand purchasing behavior, customer satisfaction, and retention opportunities to support data-driven business decisions.

### Business Problem

- **Potential Inactivity Among High-Value Customers Threatens Future Revenue**

    Several high-value customer segments show signs of prolonged inactivity or declining purchasing engagement, potentially threatening Gayanara's future revenue if these customers are not effectively retained or reactivated.

### Project Objectives

- **Retention & RFM**

  To identify high-value customer segments showing potential inactivity by analyzing RFM metrics, purchasing behavior, product preferences, and customer satisfaction. The analysis aims to uncover customer retention risks and provide actionable recommendations to improve customer engagement and protect future revenue.

### Key Business Question

- Which RFM segments contribute the most revenue yet are in the most concerning condition?
- Which product categories contribute the most revenue within each RFM segment and how can this be leveraged for personalization?
- Is there an association between how recently customers made a purchase and how frequently they purchase?
- How does customer satisfaction vary across RFM segments, and is there an association between customer satisfaction and purchasing value?
  
# Data Source

**Platform:** Ngulik Data Dataset

**Dataset:** Gayanara: Toko Fashion Online

| Source Table | Definition                                         | Columns    |
| ------------ | -------------------------------------------------- | ---------- |
| `customers`  | Customer information                               | 9 columns  |
| `orders`     | Transaction data and customer purchasing behaviour | 12 columns |
| `order_items`| Product transaction details                        | 6 columns  |
| `products`   | Product attributes                                 | 9 columns  |
| `reviews`    | Customer feedback                                  | 8 columns  |

**Data Range:** Multi-year (2022-01-01 to 2025-02-28)

**RFM Snapshot Date:** March 1, 2025 (one day after the latest transaction date of February 28, 2025), ensuring all historical transactions are included in the customer segmentation analysis.

# Cloud Environment & Tech Stack

**Tools:** SQL (MySQL) · Python (Pandas, NumPy) · Google Colab · Power BI

![Gambar 1](gambar%201.png)

# Data Cleaning

#### 1. Overview

The data cleaning process was performed using Python (Pandas, NumPy) to improve data consistency, validate data integrity, and prepare the datasets for further analysis.

The project involved five datasets: customers, orders, order_items, products, and reviews, containing 10,586 records in total.

#### 2. Data Cleaning by Table

#### A. `customers`

**Purpose:** Maintain consistent customer information and ensure customer attributes are stored in appropriate data types.

| Column            | Cleaning / Treatment                                                                                                                                                                                  |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `customer_id`       | Retained as a unique customer identifier. Checked for duplicate and NULL values.                                                                                                                      |
| `name`              | Retained as provided.                                                                                                                                                                                 |
| `email`             | Retained as provided.                                                                                                                                                                                 |
| `phone`             | Converted from numeric to string data type because phone numbers are identifiers, not numerical values. The 40 missing values were retained as NULL rather than replaced with fabricated information. |
| `city`              | Leading and trailing whitespace removed to improve consistency.                                                                                                                                       |
| `province`          | Leading and trailing whitespace removed to improve consistency.                                                                                                                                       |
| `registration_date` | Converted to datetime format to support date-based analysis.                                                                                                                                          |
| `gender`            | Leading and trailing whitespace removed.                                                                                                                                                              |
| `age_group`         | Leading and trailing whitespace removed.                                                                                                                                                              |

#### Key data quality decision:

Missing phone numbers were retained as NULL because no reliable information was available to reconstruct them. Customer registration dates were also preserved, including records involved in the identified order-date anomalies.

#### B. `orders` 

**Purpose:** Ensure transaction data is consistent and suitable for customer purchasing behavior analysis.

| Column              | Cleaning / Treatment                                                                                                                    |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `order_id`            | Retained as the primary transaction identifier. Checked for duplicate and NULL values.                                                  |
| `customer_id`         | Validated against customers.customer_id to ensure every transaction references an existing customer.                                    |
| `order_date`          | Converted to datetime format for time-based analysis and RFM calculations.                                                              |
| `total_amount_idr`    | Retained as the original transaction amount after discount. Checked for negative values and reconciled against order item subtotals.    |
| `shipping_city`       | Leading and trailing whitespace removed. Retained separately from the customer's registered city because shipping addresses may differ. |
| `shipping_province`   | Leading and trailing whitespace removed. Retained separately from the customer's registered province.                                   |
| `shipping_cost_idr`   | Retained as the original shipping cost and checked for negative values.                                                                 |
| `payment_method`      | Leading and trailing whitespace removed to improve categorical consistency.                                                             |
| `order_status`        | Leading and trailing whitespace removed and values standardized to lowercase.                                                           |
| `promo_code`          | Missing values retained as NULL because they represent transactions without a recorded promotional code.                                |
| `discount_amount_idr` | Missing values replaced with 0, representing transactions without a discount.                                                           |

#### Key data quality decisions:

1. Missing values in promo_code were retained as NULL, while missing values in discount_amount_idr were replaced with 0.
2. Transaction amounts were reconciled using the following business rule:
#### Order Total = SUM(Item Subtotal) - Discount Amount
3. All 3,000 orders passed the initial reconciliation check.
4. Orders with different shipping locations from registered customer locations were retained because customers may use alternative delivery addresses.
5. Orders dated before customer registration dates **were flagged for further investigation** **rather than automatically modified**.

**For RFM analysis, only transactions with delivered status will be included.** 
Other transaction statuses remain in the cleaned dataset for reference and further investigation.

#### C. `order_items`

**Purpose:** Validate product-level transaction details and ensure consistency between quantities, prices, and subtotals.

| Column           | Cleaning / Treatment                                                                         |
| ---------------- | -------------------------------------------------------------------------------------------- |
| `item_id`        | Retained as the primary key. Checked for duplicate and NULL values.                          |
| `order_id`       | Validated against `orders.order_id` to ensure every item belongs to an existing transaction. |
| `product_id`     | Validated against `products.product_id` to ensure every item references an existing product. |
| `quantity`       | Checked to ensure all quantities are greater than zero.                                      |
| `unit_price_idr` | Retained as the original unit price and checked for negative values.                         |
| `subtotal_idr`   | Validated against the calculated value of quantity multiplied by unit price.                 |

- All 4,986 order item records passed the initial subtotal validation.

#### D. `products`

**Purpose:** Standardize product attributes to support consistent product and category-level analysis.

| Column       | Cleaning / Treatment                                                                                                                                                |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `product_id` | Retained as the primary product identifier. Checked for duplicate and NULL values.                                                                                  |
| `name`       | Retained as provided.                                                                                                                                               |
| `category`   | Standardized using an explicit mapping to consolidate inconsistent capitalization and Indonesian-English category names.                                            |
| `sub_category`| Leading and trailing whitespace removed.                                                                                                                            |
| `price_idr`   | Retained as the original product price.                                                                                                                             |
| `stock`       | Retained as the original stock quantity.                                                                                                                            |
| `brand`       | Leading and trailing whitespace removed.                                                                                                                            |
| `material`    | Leading and trailing whitespace removed. The 9 missing values were retained as NULL because the actual material could not be reliably determined.                   |
| `avg_rating`  | Retained as provided. Differences between this field and the average rating calculated from the available review records were documented for further investigation. |

#### Category standardization:

#### The following category values were consolidated:

| Original Values        | Standardized Value |
| ---------------------- | ------------------ |
| Dress, dress           | Dress              |
| Jaket, Jacket          | Jacket             |
| Celana, Pants          | Pants              |
| Aksesoris, Accessories | Accessories        |
| Kaos, T-Shirt          | T-Shirt            |
| Kemeja, Shirt          | Shirt              |

#### Key data quality decision:

- The avg_rating column was not overwritten with ratings calculated from the reviews table. Differences may arise because the two fields could represent different review populations or calculation periods. Further investigation is required before treating them as equivalent metrics.

#### E. `reviews`

**Purpose:** Prepare customer feedback data for customer satisfaction.

| Column        | Cleaning / Treatment                                                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `review_id`    | Retained as the primary review identifier. Checked for duplicate and NULL values.                                                                                  |
| `order_id`     | Validated against orders.order_id to ensure every review references an existing transaction.                                                                       |
| `product_id`   | Validated against products.product_id to ensure every review references an existing product.                                                                       |
| `customer_id`  | Validated against customers.customer_id and checked against the customer associated with the referenced order.                                                     |
| `rating`       | Validated to ensure all ratings fall within the range of 1 to 5.                                                                                                   |
| `review_text`  | Missing values were retained as NULL. Records without review text remain usable for numerical rating analysis but are excluded from text-based sentiment analysis. |
| `review_date`  | Converted to datetime format and checked against the corresponding order date.                                                                                     |
| `helpful_count`| Retained as provided.                                                                                                                                              |
#### Key data quality decisions:

- The 120 missing review_text values were not removed because their associated rating information remains valuable for customer satisfaction analysis.
- All ratings were within the valid range of 1–5 during the initial profiling.
- Review dates were validated to ensure they did not precede their associated order dates.
- Review relationships were checked against the corresponding orders, customers, and products.

#### 3. Cross-Table Data Validation

In addition to cleaning individual tables, cross-table validation was performed to ensure data consistency across the relational structure.

| Validation                     | Result / Treatment                                                                                                                                 |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Primary key uniqueness         | No duplicate primary keys identified during initial profiling.                                                                                     |
| Foreign key integrity          | No orphan records identified in the initial profiling.                                                                                             |
| Order-to-item reconciliation   | All 3,000 orders matched the calculated order total after discount.                                                                                |
| Order item subtotal validation | All 4,986 records matched quantity multiplied by unit price.                                                                                       |
| Review rating validation       | All ratings were within the valid range of 1–5.                                                                                                    |
| Review date validation         | Review dates did not precede their associated order dates.                                                                                         |
| Registration date anomaly      | 795 orders were flagged because their order dates preceded customer registration dates. These records were retained pending further investigation. |

### Final Data Quality Report

Conducted final data quality validation on all cleaned datasets to verify data consistency, completeness, accuracy, and referential integrity. Each validation check was assigned a **PASS**, **FAIL** or **REVIEW** status based on predefined quality criteria. The final report documented validation results and highlighted any remaining data quality issues for transparency.

# Analysis Method & Feature Engineering

## RFM Base & Scoring

RFM metrics are computed from orders_cleaned and order_items_cleaned filtered to order_status = ‘delivered’.

| Dimension | Definition                                                            | Scoring Logic                                                                            |
| --------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Recency   | Days between the RFM snapshot date and the customer's last order date | `NTILE(5)` ordered by Recency descending. Lower Recency receives a higher score (5).     |
| Frequency | Count of distinct orders per customer                                 | `NTILE(5)` ordered by Frequency ascending. Higher Frequency receives a higher score (5). |
| Monetary  | Total `subtotal_idr` per customer                                     | `NTILE(5)` ordered by Monetary ascending. Higher Monetary receives a higher score (5).   |

**Average FM:** The average of the Frequency and Monetary scores, used as a combined proxy for customer value.

## RFM Segmentation Rules

| Segment            | Condition       |
| ------------------ | --------------- |
| Champions          | r=5, avg_fm ≥ 4 |
| Loyal Customers    | r≥3, avg_fm ≥ 4 |
| Potential Loyalist | r≥4, avg_fm ≥ 2 |
| New Customers      | r=5, avg_fm < 2 |
| Promising          | r=4, avg_fm < 2 |
| Need Attention     | r=3, avg_fm ≥ 3 |
| About to Sleep     | r=3, avg_fm < 3 |
| Cant Lose Them     | r≤1, avg_fm ≥ 4 |
| At Risk            | r≤2, avg_fm ≥ 3 |
| Hibernating        | r≤2, avg_fm < 3 |

***Methodology Note:*** A total of 795 orders were recorded before their corresponding customer registration dates; these records were retained without altering the original dates. RFM analysis includes only orders with a Delivered status. Customer satisfaction analysis is limited to customers with available reviews from delivered transactions, as not all customers submitted reviews.

## Customer Satisfaction Rules

| Satisfaction Group   | Average Customer Rating |
| -------------------- | ----------------------- |
| Low satisfaction     | ≤ 2.00                  |
| Neutral Satisfaction | > 2.00 and < 4.00       |
| High Satisfaction    | ≥ 4.00                  |

## Final Analytical Tables

| Table                         | Contents                                                                                                       | Used For                       |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| `rfm_scores`                  | RFM scores and customer segment per customer                                                                   | All retention analysis         |
| `average_days_between_orders` | Average days between orders per segment                                                                        | Purchase interval analysis     |
| `top3_product_summary`        | Top 3 product categories per segment by revenue contribution                                                   | Category affinity analysis     |
| `value_summary`               | Average CLV, total revenue, total orders, average Recency, average Frequency, and average Monetary per segment | Revenue-at-risk quantification |
| `customer_satisfaction`       | Satisfaction group (low, neutral, and high) based on average customer rating per segment                       | Customer satisfaction analysis |

# Dashboard

https://github.com/user-attachments/assets/0f4e2f0f-51c5-444b-92f3-89a869c37752

# Key Findings

### 1. 6.4x Longer Recency Among Loyal Customers, While Hibernating Dominates the Customer Base

(A retention warning behind 46.4% of total revenue.)

Gayanara Fashion Store generates a significant portion of its revenue from high-value customer segments. However, differences in purchasing recency indicate a potential retention concern that requires further attention.

![Gambar 2](gambar%202.png)

| Customer Segment   | Unique Users | Revenue (Juta/Million) | Revenue Contribution (%) | Avg Recency |
| ------------------ | ------------ | ---------------------- | ------------------------ | ----------- |
| Loyal Customers    | 108          | Rp 242M                | 27,58%                   | 146         |
| Champions          | 72           | Rp 165M                | 18,82%                   | 23          |
| At Risk            | 97           | Rp 147M                | 16,74%                   | 427         |
| Potential Loyalist | 125          | Rp 115M                | 13,14%                   | 67          |
| Hibernating        | 174          | Rp 92M                 | 10,45%                   | 597         |
| Need Attention     | 31           | Rp 39M                 | 4,46%                    | 216         |
| About to Sleep     | 65           | Rp 36M                 | 4,10%                    | 216         |
| Can’t Lose Them    | 17           | Rp 31M                 | 3,56%                    | 584         |
| New Customers      | 13           | Rp 6M                  | 0,64%                    | 25          |
| Promising          | 15           | Rp 4M                  | 0,51%                    | 111         |

#### The Insights:

- **High-value customers contribute significantly to revenue.**

    Loyal Customers (108 customers) and Champions (72 customers) generate a combined revenue of **Rp407 million** **(46.4% of total revenue)**. However, Loyal Customers have a significantly higher average Recency of **146 days**, compared to only **23 days** for Champions. This 6.4-fold difference suggests that purchasing activity among Loyal Customers is considerably less recent, highlighting the need for proactive retention efforts before their engagement declines further.

- **Hibernating represents the largest customer segment.**

  With 174 customers (24.3% of the 717 RFM-segmented customers), Hibernating accounts for the largest share of GAYANARA's customer base, highlighting a substantial opportunity for customer reactivation.

- **A substantial portion of revenue comes from potentially inactive customer segments.**

    At Risk, Can't Lose Them, and Hibernating customers collectively contribute **Rp270 million** **(30.7% of total revenue)**. This indicates that a considerable share of revenue is associated with segments requiring retention or reactivation strategies to protect existing customer value.

### 2. 421 Days Between Orders, Yet Potential Loyalists Remain Recently Active

**(Purchase Behavior:** Recent activity, purchase frequency, and customer value reveal different purchasing patterns across segments.)

Customer purchasing behavior varies across segments, as recent purchasing activity does not always indicate frequent purchases or consistent buying patterns. Differences in purchase frequency, transaction intervals, and customer value reveal distinct opportunities for customer engagement and retention.

![Gambar 3](gambar%203.png)

| Customer Segments  | Total Orders | AOV         | Avg CLV       | Avg Days Between Orders |
| ------------------ | ------------ | ----------- | ------------- | ----------------------- |
| Champions          | 295          | Rp. 559.972 | Rp. 2.294.331 | 253                     |
| New Customers      | 14           | Rp. 403.811 | Rp. 434.873   | 166                     |
| Potential Loyalist | 290          | Rp. 397.634 | Rp. 922.512   | 421                     |
| Promising          | 16           | Rp. 280.896 | Rp. 299.622   | 218                     |
| Loyal Customers    | 444          | Rp. 545.173 | Rp. 2.241.268 | 211                     |
| About to Sleep     | 99           | Rp. 363.802 | Rp. 554.099   | 361                     |
| Need Attention     | 78           | Rp. 501.922 | Rp. 1.262.900 | 344                     |
| At Risk            | 273          | Rp. 538.165 | Rp. 1.514.629 | 229                     |
| Can’t Lose Them    | 57           | Rp. 547.652 | Rp. 1.836.244 | 165                     |
| Hibernating        | 210          | Rp. 436.858 | Rp. 527.243   | 232                     |

#### The Insights:

- **Recent purchases do not necessarily indicate strong purchasing frequency.**

    Champions and Loyal Customers demonstrate relatively high purchase frequency, averaging approximately 4.1 orders per customer. However, Potential Loyalists have a relatively recent average Recency of 67 days but average only 2.3 orders per customer. New Customers and Promising also show lower purchase frequency, averaging approximately 1.1 orders per customer. This indicates that recent purchasing activity alone does not necessarily reflect established repeat-purchasing behavior. In particular, New Customers, Promising, and Potential Loyalists represent opportunities to encourage repeat purchases and strengthen customer engagement.

- **Customer value and purchase intervals do not always move together.**

    Champions generate the highest average total spending per customer, reaching Rp2.29 million during the analysis period, followed by Can't Lose Them (Rp1.84 million), while Loyal Customers contribute an average of Rp2.24 million per customer. Interestingly, Champions have an average of 253 days between orders, compared to 211 days for Loyal Customers. Potential Loyalists show an even longer interval of 421 days, despite having a relatively recent average Recency of 67 days.

- This suggests that customer value and purchasing consistency should be assessed separately. A longer historical purchase interval does not automatically mean a customer currently has low value or is inactive.

#### Why It Matters

- The differences in purchasing frequency, recency, and transaction intervals indicate that customer value does not always translate into consistent purchasing behavior. Without differentiated engagement strategies, the business may miss opportunities to convert recent customers into repeat buyers, maintain high-value customer relationships, and reactivate inactive customers.
  
### 3. Approximately 28–29% of Reviews from High-Value Segments Are Not Positive

Customer reviews indicate generally positive satisfaction across several RFM segments. However, positive ratings remain below 80% among key high-value segments, while comparisons across satisfaction groups reveal that higher satisfaction does not necessarily correspond to stronger purchasing activity.

![Gambar 4](gambar%204.png)

| Metrics                     | Low Satisfaction | Neutral Satisfaction | High Satisfaction |
| --------------------------- | ---------------- | -------------------- | ----------------- |
| Customers                   | 39               | 185                  | 443               |
| Average Rating              | 1.58             | 3.30                 | 4.52              |
| Average Frequency           | 1.51             | 3.05                 | 2.47              |
| Monetary                    | Rp 800.000       | Rp. 1.506.005        | Rp. 1.222.000     |
| Average Days Between Orders | 337              | 253                  | 298               |

#### The Insights:

- **High-value customer segments do not consistently achieve high positive** **review rates.**

    Despite their strong contribution to historical customer revenue, Champions and Loyal Customers record positive review rates of only **72.07% and 70.89%**, respectively. This means approximately 28–29% of their reviews are neutral or negative.
    Meanwhile, Can't Lose Them records a higher positive review rate of 77.08%, and New Customers lead with 84.62%. This suggests that high customer value does not automatically translate into consistently positive customer experiences. The remaining neutral and negative reviews among Champions and Loyal Customers may provide opportunities to identify and address customer experience issues.

- **Hibernating customers show the highest negative review sentiment among the** **reported segments.**

    Hibernating customers record positive review rate at **69.59%** and the highest negative review rate at **18.71%**. This pattern may indicate customer experience issues that deserve further investigation, particularly given the segment's relatively long average Recency of 597 days from the previous analysis. However, reviews alone cannot establish whether dissatisfaction caused customers to become inactive.

- **Higher customer satisfaction does not necessarily indicate stronger** **purchasing activity.**

    High Satisfaction is the largest customer group, consisting of **443 customers**, with an average rating of 4.52. However, Neutral Satisfaction customers demonstrate stronger purchasing metrics despite having lower ratings.

#### Why It Matters

- High-value customers still have room for customer experience improvement.
- Inactive customers may require both retention and experience evaluation.
- Customer satisfaction alone is not sufficient to measure customer value.

**Note:** Rating percentages are calculated based on the total number of reviews within each customer segment, rather than the number of individual customers.
  
### 4. Different Product Category Revenue Patterns Across Customer Tiers

| Profile     | RFM Segments                                         | Top Categories                             |
| ----------- | ---------------------------------------------------- | ------------------------------------------ |
| Premium     | Champions, Loyal Customers, At Risk, Can't Lose Them | Dress, Jacket, Shirt, T-Shirt, Accessories |
| Entry-Level | Potential Loyalist, Hibernating, New Customers       | Accessories, Pants, Jacket, Shirt          |

#### The Insight:

- **Premium Profile**

    Dress is a recurring top-performing product category across Champions and Loyal Customers. However, their purchasing patterns differ: Champions show stronger revenue contributions from Dress, Shirt, and T-Shirt, while Loyal Customers generate higher contributions from Jacket, Dress, and Accessories.

#### Why It Matters:

Premium customers do not necessarily share identical product preferences. Historical purchasing behavior can be used to develop more relevant product recommendations and personalized retention campaigns for each RFM segment.

- **Entry-Level Profile**

Accessories account for 51.34% of Promising segment revenue, making them a dominant product category within this segment. In contrast, New Customers generate their highest category revenue contributions from Pants (28.37%) and Jacket (27.88%).

#### Why It Matters:

Entry-Level customers demonstrate different product purchasing patterns. **These insights create opportunities for targeted cross-selling and product recommendations to encourage repeat purchases and strengthen customer engagement.**

# Insight & Business Recommendation

#### P1 – High Value Customer Retention (Champions & Loyal Customers)

Champions and Loyal Customers are important revenue contributors, generating approximately Rp407 million or 46.4% of total revenue. However, Loyal Customers have an average Recency of 146 days, compared with only 23 days for Champions. This indicates a potential decline in purchasing engagement among Loyal Customers, making proactive retention efforts important to protect future revenue.

**Recommendation Objective:** Maintain purchasing engagement and encourage repeat purchases.

| Element                    | Detail                                                                                                                                                                                    |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Strategy                   | Stratified A/B Testing based on RFM segment and historical product category affinity.                                                                                                     |
| Sub-buckets                | Champions: Dress, Shirt, and T-Shirt. Loyal Customers: Jacket, Dress, and Accessories.                                                                                                    |
| Randomization              | Independent 50/50 randomization within each RFM segment.                                                                                                                                  |
| Group A (Control)          | Standard customer communication containing general store updates and collection information.                                                                                              |
| Group B (Treatment)        | Personalized retention communication featuring relevant new collections, product recommendations, and store updates.                                                                 |
| Campaign Period            | Initial campaign rollout during Weeks 1–3.                                                                                                                                                |
| Conversion Window          | 270 days after campaign launch (proposed observation period).                                                                                                                             |
| Primary Metric             | 270-Day Repeat Purchase Rate.                                                                                                                                                             |
| AOV Reference              | Rp. 559.972 (Champions) and Rp. 545.173 (Loyal Customers) calculated from segment transaction data.                                                                                       |
| Guardrail Metrics          | Average Revenue per Customer, Discount-to-Revenue Ratio, Cancellation & Return Rate, Average Rating.                                                                                                      |
| Success Threshold          | An increase in the 270-Day Repeat Purchase Rate in the treatment group compared with the control group, evaluated based on effect size, statistical significance, and business relevance. |
| Exit Criteria — Scale Up   | Expand the program if the treatment group demonstrates a meaningful improvement in repeat purchase rate while maintaining healthy AOV and other guardrail metrics.                        |
| Exit Criteria — Reevaluate | Reassess customer engagement strategies, recommendation relevance, and communication timing if the observed improvement is not practically meaningful or guardrail metrics deteriorate.   |

**Note:** A 270-day conversion window is proposed based on the historical average days between orders of the target segments. Champions have an average purchase interval of 253 days, while Loyal Customers have an average of 211 days.
The proposed 270-day observation period exceeds both historical averages, providing a longer timeframe to evaluate repeat purchasing behavior among high-value customers.

#### P1 – Personalized Win-Back Campaign (At Risk and Can’t Lose Them)

At Risk and Can't Lose Them collectively generate approximately Rp178 million, representing 20.3% of Gayanara's total historical revenue.

Among these segments, At Risk and Can't Lose Them customers have average Recency values of 427 days and 584 days, respectively. Despite their prolonged inactivity, these customers have previously contributed meaningful historical revenue. This creates an opportunity to recover purchasing engagement through targeted win-back campaigns.

**Recommendation Objective:** Reactivate previously valuable customers who have become inactive.

| Element                    | Detail                                                                                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Strategy                   | Stratified A/B Testing based on RFM segment and historical product category affinity.                                                                                                 |
| Sub-buckets                | Can’t Lose Them: Accessories, Dress, Jacket. At Risk: Jacket, Shirt, T-Shirt                                                                                                          |
| Randomization              | Independent 50/50 randomization within each RFM segment.                                                                                                                              |
| Group A (Control)          | Generic win-back email containing general store updates and promotional information.                                                                                                  |
| Group B (Treatment)        | Personalized comeback email featuring previously purchased product categories, relevant product recommendations, cross-selling products or bundling products and time-limited category-specific reactivation vouchers.            |
| Campaign Period            | Initial campaign rollout during Weeks 1–3.                                                                                                                                            |
| Conversion Window          | 30 days after campaign delivery.                                                                                                                                                      |
| Primary Metric             | 30-Day Reactivation Rate.                                                                                                                                                             |
| AOV Reference              | Rp. 547.652 (Can’t Lose Them) and Rp. 538.165 (At Risk) calculated from segment transaction data.                                                                                     |
| Guardrail Metrics          | Discount-to-Revenue Ratio, AOV, Cancellation & Return Rate, and Average Rating.                                                                                                                        |
| Success Threshold          | An increase in the 30-Day Reactivation Rate in the treatment group compared with the control group, evaluated based on effect size, statistical significance, and business relevance. |
| Exit Criteria — Scale Up   | Expand the campaign if the treatment group demonstrates a meaningful improvement in reactivation rate and generates transactions with acceptable AOV and promotional efficiency.      |
| Exit Criteria — Reevaluate | Reassess the campaign if reactivation improvement is not practically meaningful, promotional costs become excessive, or transaction quality deteriorates.                             |

#### P1 – Entry Level Customer Growth Program

New Customers and Potential Loyalist represent customer segments with opportunities to develop stronger purchasing engagement.

New Customers have an average purchase frequency of approximately 1.1 orders, indicating an opportunity to encourage their second purchase. Meanwhile, Potential Loyalist customers have an average purchase frequency of 2.3 orders, suggesting that further engagement initiatives may help strengthen their repeat purchasing behavior.

The program aims to develop early-stage customer relationships through relevant product recommendations, complementary product discovery, and personalized purchase incentives.

| Element                             | Detail                                                                                                                                                                                         |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Strategy                            | Stratified A/B Testing based on RFM segment and historical product category affinity.                                                                                                          |
| Sub-buckets                         | New Customer: Accessories, Jacket, Shirt. Potential Loyalist: Jacket, Shirt, T-Shirt                                                                                                           |
| Randomization                       | Independent 50/50 randomization within each RFM segment.                                                                                                                                       |
| Group A (Control)                   | Standard post-purchase communication containing general store updates and product information.                                                                                                 |
| Group B (Treatment)                 | Second purchase voucher, personalized first-purchase category                                                                                                                                  |
| Campaign Period                     | Initial campaign rollout during Weeks 1–3.                                                                                                                                                     |
| Primary Metric — New Customers      | Second Purchase Conversion Rate.                                                                                                                                                               |
| Primary Metric — Potential Loyalist | Repeat Purchase Rate.                                                                                                                                                                          |
| AOV Reference                       | Rp. 397.634 (Potential Loyalist) and Rp. 403.811 (New Customers) calculated from segment transaction data.                                                                                     |
| Guardrail Metrics                   | Average Order Value, Discount-to-Revenue Ratio, Cancellation & Return Rate, and Average Rating.                                                                                                                                 |
| Success Threshold                   | An increase in the relevant repeat-purchase metric in the treatment group compared with the control group, evaluated based on effect size, statistical significance, and business relevance.   |
| Exit Criteria — Scale Up            | Expand the program if the treatment group demonstrates a meaningful improvement in the relevant purchasing metric while maintaining acceptable AOV and other guardrail performance.            |
| Exit Criteria — Reevaluate          | Reassess customer targeting, recommendation relevance, campaign timing, and promotional incentives if the observed improvement is not practically meaningful or guardrail metrics deteriorate. |

#### Data Cleaning: https://colab.research.google.com/drive/12wrahblcBbr7MMwND4_VwqpBZABUlebS?usp=sharing
#### MySQL Code (RFM & Satisfaction Analysis): https://drive.google.com/file/d/1peNgqVe7rdd0-e6lcqtnnyrAO3xWenyK/view?usp=sharing

