# Hotel Booking & Revenue Optimization Analysis

## Final Data Analytics Project Report

**Project Domain:** Hospitality and Hotel Management
**Dataset:** Hotel Booking Demand – Kaggle
**Tools & Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter Notebook

---

# 1. Project Introduction

The hotel industry manages thousands of bookings, cancellations, customer preferences, room prices, and seasonal demands. Understanding this information is important for improving hotel performance and revenue.

This project analyzes hotel booking data to identify booking patterns, understand customer cancellation behavior, compare hotel performance, and discover opportunities to improve revenue.

The analysis focuses on two types of hotels:

- City Hotel
- Resort Hotel

The project uses Python libraries to clean, analyze, visualize, and statistically investigate the booking data.

# 2. Project Objectives

The main objectives are:

1. Understand why customers cancel hotel bookings.
2. Identify months with the highest and lowest booking demand.
3. Compare City Hotel and Resort Hotel performance.
4. Identify customer types and market segments that generate more bookings.
5. Estimate potential room revenue associated with canceled bookings.
6. Analyze booking patterns and customer behavior.
7. Identify relationships between different booking variables.
8. Provide business recommendations to reduce cancellations and improve revenue.

# 3. Dataset Description

The Hotel Booking Demand dataset was obtained from Kaggle.

### Original dataset

| Description   |     Value |
| ------------- | --------: |
| Total records |   119,390 |
| Total columns |        32 |
| Hotel types   |         2 |
| Data period   | 2015–2017 |

### Important columns

| Column                    | Description                              |
| ------------------------- | ---------------------------------------- |
| hotel                     | City Hotel or Resort Hotel               |
| is_canceled               | Indicates whether a booking was canceled |
| lead_time                 | Days between booking and arrival         |
| arrival_date_month        | Month of arrival                         |
| stays_in_weekend_nights   | Weekend nights stayed                    |
| stays_in_week_nights      | Weekday nights stayed                    |
| adults                    | Number of adults                         |
| children                  | Number of children                       |
| country                   | Customer country                         |
| market_segment            | Booking market segment                   |
| distribution_channel      | Booking distribution channel             |
| adr                       | Average Daily Rate                       |
| deposit_type              | Deposit payment type                     |
| customer_type             | Type of customer                         |
| total_of_special_requests | Number of special requests               |
| reservation_status        | Final booking status                     |

# 4. Data Cleaning and Preparation

Data cleaning was performed before starting the analysis to improve data quality.

### Cleaning activities

1. Created a separate working dataset using `df.copy()`.
2. Identified and removed duplicate records.
3. Checked missing values in all columns.
4. Replaced missing country values with `Unknown`.
5. Filled four missing children values with 0 as a working assumption.
6. Retained missing agent and company IDs because they represent identifiers.
7. Identified negative ADR values and removed the one invalid record.
8. Investigated extreme ADR values using the IQR method.
9. Retained potential ADR outliers for further investigation.
10. Investigated zero-guest and zero-night bookings without automatically deleting them.
11. Corrected relevant data types.
12. Created additional columns for business analysis.

### Additional columns created

| Column            | Purpose                                  |
| ----------------- | ---------------------------------------- |
| total_guests      | Total adults, children, and babies       |
| total_nights      | Total weekend and weekday nights         |
| potential_revenue | Estimated ADR multiplied by total nights |
| adr_outlier       | Identifies unusually high ADR values     |
| zero_guest_flag   | Identifies bookings with zero guests     |
| agent_missing     | Identifies missing agent IDs             |
| company_missing   | Identifies missing company IDs           |
| lead_time_group   | Groups bookings based on lead time       |

### Final cleaned dataset

| Description               |                      Value |
| ------------------------- | -------------------------: |
| Final records             |                     87,395 |
| Final columns             |                         35 |
| Duplicate records         |                    Removed |
| Negative ADR records      |                    Removed |
| Missing agent/company IDs |                   Retained |
| ADR outliers              | Retained for investigation |

The cleaned dataset was used for all subsequent analysis.

# 5. Exploratory Data Analysis (EDA)

EDA was performed to understand booking patterns, cancellations, hotel performance, pricing, and customer behavior.

## 5.1 Hotel Booking Distribution

- City Hotel: 61.13%
- Resort Hotel: 38.87%

**Finding:** City Hotel received a larger share of total bookings.

## 5.2 Monthly Booking Demand

| Month     | Bookings |
| --------- | -------: |
| January   |    4,693 |
| February  |    6,098 |
| March     |    7,512 |
| April     |    7,908 |
| May       |    8,355 |
| June      |    7,765 |
| July      |   10,057 |
| August    |   11,257 |
| September |    6,690 |
| October   |    6,934 |
| November  |    4,995 |
| December  |    5,131 |

**Finding:** August had the highest booking demand, while January had the lowest.

## 5.3 Customer Type Distribution

| Customer Type   | Bookings |
| --------------- | -------: |
| Transient       |   71,986 |
| Transient-Party |   11,726 |
| Contract        |    3,139 |
| Group           |      544 |

**Finding:** Transient customers accounted for approximately 82.37% of bookings.

## 5.4 Cancellation Analysis

| Customer Type   | Cancellation Rate |
| --------------- | ----------------: |
| Contract        |            16.31% |
| Group           |             9.93% |
| Transient       |            30.11% |
| Transient-Party |            15.24% |

**Finding:** Transient customers had the highest cancellation rate.

## 5.5 Country Analysis

The top booking countries were:

1. Portugal (PRT): 27,453
2. United Kingdom (GBR): 10,432
3. France (FRA): 8,837
4. Spain (ESP): 7,252
5. Germany (DEU): 5,387

**Finding:** Portugal contributed the largest number of bookings.

## 5.6 Cancellation Rate by Lead Time

| Lead Time    | Cancellation Rate |
| ------------ | ----------------: |
| 0–7 days     |             9.65% |
| 8–30 days    |            25.37% |
| 31–90 days   |            32.01% |
| 91–180 days  |            34.98% |
| 181–365 days |            39.68% |
| 365+ days    |            40.88% |

**Finding:** Cancellation rates generally increased with longer lead times.

## 5.7 Special Requests and Cancellation

| Special Requests | Cancellation Rate |
| ---------------- | ----------------: |
| 0                |            33.20% |
| 1                |            22.41% |
| 2                |            21.29% |
| 3                |            17.13% |
| 4                |            10.62% |
| 5                |             5.56% |

**Finding:** More special requests were associated with lower cancellation rates. The five-request group had a very small sample size.

## 5.8 Deposit Type and Cancellation

| Deposit Type | Cancellation Rate |
| ------------ | ----------------: |
| No Deposit   |            26.69% |
| Non Refund   |            94.70% |
| Refundable   |            24.30% |

**Finding:** Non Refund bookings showed an unusually high cancellation rate, requiring further investigation.

## 5.9 ADR Analysis

Average ADR by hotel:

| Hotel        | Average ADR |
| ------------ | ----------: |
| City Hotel   |      110.99 |
| Resort Hotel |       99.03 |

**Finding:** City Hotel had a higher average daily room rate overall.

## 5.10 c

Estimated booking value was calculated using:

`potential_revenue = adr * total_nights`

| Booking Status | Estimated Revenue |
| -------------- | ----------------: |
| Completed      |     22,976,960.13 |
| Canceled       |     11,484,042.98 |
| Total          |     34,461,003.11 |

Canceled booking value represented approximately 33.32% of the total estimated booking value.

**Finding:** Canceled bookings represented a substantial amount of potential room revenue.

This is an estimate of booking value, not confirmed lost revenue. It does not account for cancellation fees, refunds, or whether rooms were resold.

# 6. Business Analysis

Business analysis was conducted to answer practical questions that hotel management may face.

## 6.1 Business Problem: How Can Hotels Reduce Cancellations?

Overall booking performance:

| KPI                | Result |
| ------------------ | -----: |
| Total Bookings     | 87,395 |
| Canceled Bookings  | 24,025 |
| Completed Bookings | 63,370 |
| Cancellation Rate  | 27.49% |

A proposed target was to reduce the cancellation rate below 22%.

Under the assumption that booking volume stays the same:

- Current canceled bookings: 24,025
- Target canceled bookings: approximately 19,227
- Potential reduction: approximately 4,798 cancellations
- Average estimated booking value: 394.31
- Estimated revenue opportunity: approximately 1,891,954.22

This is a scenario estimate, not guaranteed additional revenue or profit.

### Recommendations

- Send booking reminders to customers who reserve far in advance.
- Monitor customers with previous cancellation histories.
- Work with Online TA partners to improve booking confirmations.
- Investigate the unusually high cancellation rate for Non Refund bookings.
- Improve communication and engagement with customers.

## 6.2 Business Problem: How Can Hotels Increase Revenue?

Estimated completed-booking revenue by hotel:

| Hotel        | Estimated Revenue |
| ------------ | ----------------: |
| City Hotel   |     12,159,645.91 |
| Resort Hotel |     10,817,314.22 |

**Finding:** City Hotel generated higher total estimated room revenue.

Monthly revenue analysis showed August as the highest-revenue month.

### Monthly revenue by hotel

City Hotel performed strongly throughout most of the year, while Resort Hotel generated particularly high revenue during July and August.

### Recommendations

- Prepare additional staff and resources for July and August.
- Consider seasonal pricing strategies.
- Introduce promotions during lower-revenue months.
- Study Resort Hotel's strong summer performance.

## 6.3 Business Problem: Average Booking Value by Market Segment

| Market Segment | Average Booking Value |
| -------------- | --------------------: |
| Direct         |                390.10 |
| Online TA      |                388.75 |
| Offline TA/TO  |                388.61 |
| Aviation       |                378.95 |
| Groups         |                255.94 |
| Corporate      |                130.67 |
| Complementary  |                  7.82 |

**Finding:** Direct bookings had the highest average booking value.

## 6.4 Business Problem: Average Booking Value by Hotel

| Hotel        | Average Booking Value |
| ------------ | --------------------: |
| Resort Hotel |                416.19 |
| City Hotel   |                325.31 |

**Finding:** Resort Hotel had approximately 28% higher average booking value.

## 6.5 Business Problem: Average Stay Duration

| Hotel        | Average Stay |
| ------------ | -----------: |
| Resort Hotel |  4.20 nights |
| City Hotel   |  2.99 nights |

**Finding:** Resort Hotel customers stayed approximately 1.21 nights longer on average.

## 6.6 Business Problem: Revenue by Customer Type

Estimated completed-booking revenue:

| Customer Type   | Estimated Revenue |
| --------------- | ----------------: |
| Transient       |     18,519,705.20 |
| Transient-Party |      2,932,586.61 |
| Contract        |      1,405,400.45 |
| Group           |        119,267.87 |

**Finding:** Transient customers generated the largest estimated revenue contribution.

## 6.7 Business Problem: Monthly Average Booking Value

- August: 603.65
- July: 553.92
- June: 424.39
- January: 193.00

**Finding:** August had the highest average booking value, while January had the lowest.

## 6.8 Business Problem: Revenue Contribution by Market Segment

| Market Segment | Revenue Contribution |
| -------------- | -------------------: |
| Online TA      |               56.46% |
| Offline TA/TO  |               20.00% |
| Direct         |               17.09% |
| Groups         |                4.02% |
| Corporate      |                2.11% |
| Aviation       |                0.30% |
| Complementary  |                0.02% |

**Finding:** The top three market segments contributed approximately 93.55% of estimated room revenue.

## 6.9 Business Problem: Revenue by Distribution Channel

| Channel   | Estimated Revenue |
| --------- | ----------------: |
| TA/TO     |     18,218,288.67 |
| Direct    |      4,040,455.79 |
| Corporate |        686,872.81 |
| GDS       |         30,779.36 |
| Undefined |            563.50 |

**Finding:** TA/TO generated the largest estimated room revenue.

## 6.10 Business Problem: Revenue by Stay Duration

| Stay Duration | Estimated Revenue |
| ------------- | ----------------: |
| 1 Night       |      1,309,539.94 |
| 2–3 Nights    |      6,420,275.70 |
| 4–7 Nights    |     11,784,912.07 |
| 8–14 Nights   |      3,188,881.54 |
| 15+ Nights    |        273,350.88 |

**Finding:** Stays of 4–7 nights generated the largest estimated revenue contribution.

## 6.11 Business Problem: Booking Success Rate by Hotel

| Hotel        | Total Bookings | Completed Bookings | Success Rate |
| ------------ | -------------: | -----------------: | -----------: |
| City Hotel   |         53,428 |             37,379 |       69.96% |
| Resort Hotel |         33,967 |             25,991 |       76.52% |

**Finding:** City Hotel had more bookings, but Resort Hotel had a higher completed-booking percentage.

## 6.12 Other Important Findings

- Online TA had a high cancellation rate of 35.35%.
- Corporate bookings had a high booking success rate of 87.89%.
- Online TA had a lower success rate of 64.65%.
- Resort Hotel had higher average booking values across all customer types.
- Resort Hotel performed especially well in July and August.
- City Hotel had higher ADR in most months.
- The Non Refund deposit category had an unusually high cancellation rate in both hotel types.

# 7. Data Visualization

Matplotlib and Seaborn were used to create visual representations of the analysis.

The visualization work included:

1. Completed vs canceled bookings.
2. Booking distribution by hotel type.
3. Cancellation rate by hotel.
4. Monthly booking trends.
5. Monthly bookings by hotel type.
6. Monthly cancellation rate.
7. Revenue by hotel type.
8. Monthly revenue by hotel type.
9. Revenue by market segment.
10. Revenue by customer type.
11. Cancellation rate by lead time.
12. Cancellation rate heatmap.
13. Monthly ADR by hotel.
14. Average booking value heatmap.

A combined dashboard layout was also prepared to bring multiple graphs together for easier comparison.

**Purpose:** Visualizations make it easier to identify trends, compare categories, and communicate business findings.

# 8. Statistical Analysis Using SciPy

Statistical analysis was performed using SciPy to investigate whether observed differences and relationships were statistically meaningful.

A significance level of 0.05 was used.

## 8.1 Independent T-Test

### Problem 1: Average ADR by Hotel

Compared the average ADR of City Hotel and Resort Hotel using Welch's Independent T-Test.

Previously calculated averages:

- City Hotel: 110.99
- Resort Hotel: 99.03

The exact p-value and test output were not included in the shared results.

### Problem 2: Lead Time by Booking Status

| Metric                        |           Result |
| ----------------------------- | ---------------: |
| Average lead time – Canceled  |      105.72 days |
| Average lead time – Completed |       70.10 days |
| P-value                       | Displayed as 0.0 |

**Conclusion:** There is strong statistical evidence of a difference in average lead time between canceled and completed bookings.

Canceled bookings had approximately 35.62 more lead-time days on average.

### Problem 3: ADR by Previous Cancellation History

Compared ADR between customers with and without previous cancellations.

The exact test output was not included in the shared results.

## 8.2 Chi-Square Test

### Problem 4: Hotel Type vs Cancellation

A Chi-Square Test was prepared to check the association between hotel type and cancellation.

The exact output was not included in the shared results.

### Problem 5: Market Segment vs Cancellation

| Result     |            Value |
| ---------- | ---------------: |
| Chi-Square |          4268.53 |
| P-value    | Displayed as 0.0 |

**Conclusion:** There is strong statistical evidence of an association between market segment and booking cancellation.

### Problem 6: Deposit Type vs Cancellation

| Result     |            Value |
| ---------- | ---------------: |
| Chi-Square |          2380.96 |
| P-value    | Displayed as 0.0 |

**Conclusion:** There is strong statistical evidence of an association between deposit type and booking cancellation.

### Problem 7: Customer Type vs Cancellation

| Result     |           Value |
| ---------- | --------------: |
| Chi-Square |         1410.93 |
| P-value    | 1.2523 × 10⁻³⁰⁵ |

**Conclusion:** There is strong statistical evidence of an association between customer type and booking cancellation.

## 8.3 Correlation Analysis

### Problem 8: Lead Time vs ADR

| Result      |          Value |
| ----------- | -------------: |
| Correlation |         0.0236 |
| P-value     | 3.0243 × 10⁻¹² |

**Conclusion:** A statistically significant but extremely weak positive linear relationship exists between lead time and ADR.

### Problem 9: Total Nights vs Potential Revenue

| Result      |            Value |
| ----------- | ---------------: |
| Correlation |           0.7416 |
| P-value     | Displayed as 0.0 |

**Conclusion:** A strong positive relationship exists between total nights and estimated room revenue.

This relationship is partly expected because total nights is directly used to calculate potential revenue.

### Problem 10: Special Requests vs Cancellation

| Result      |           Value |
| ----------- | --------------: |
| Correlation |         -0.1206 |
| P-value     | 3.4398 × 10⁻²⁸⁰ |

**Conclusion:** A statistically significant but weak negative relationship exists between special requests and cancellation.

Customers making more special requests tended to have lower cancellation rates.

## 8.4 ANOVA Test

### Problem 11: ADR by Market Segment

| Result      |            Value |
| ----------- | ---------------: |
| F-Statistic |          2249.45 |
| P-value     | Displayed as 0.0 |

**Conclusion:** There is strong statistical evidence that average ADR is not equal across all market segments.

At least one market segment has a different average ADR.

### Problem 12: ADR by Customer Type

| Result      |            Value |
| ----------- | ---------------: |
| F-Statistic |           671.67 |
| P-value     | Displayed as 0.0 |

**Conclusion:** There is strong statistical evidence that average ADR differs across customer types.

At least one customer type has a different average ADR.

### Statistical interpretation notes

- A p-value displayed as 0.0 is an extremely small value rounded by Python, not necessarily exactly zero.
- Statistical significance does not prove causation.
- Correlation measures association, not cause and effect.
- ANOVA identifies whether at least one group differs; post-hoc testing is required to identify the specific groups.
- Chi-Square expected frequencies and ANOVA assumptions should be checked before final statistical conclusions.

# 9. Key Business Recommendations

Based on the overall analysis, the following recommendations are proposed.

### 1. Reduce booking cancellations

- Monitor bookings with longer lead times.
- Send confirmation messages and arrival reminders.
- Track customers with previous cancellation histories.
- Investigate unusual cancellation patterns in Non Refund bookings.

### 2. Improve Online TA performance

- Monitor cancellation rates from Online TA.
- Improve confirmation processes with travel agency partners.
- Review channel commissions and booking conditions.
- Encourage suitable direct booking opportunities.

### 3. Improve seasonal revenue

- Prepare for high demand during July and August.
- Plan staff and room availability according to seasonal demand.
- Introduce promotions during lower-revenue months.
- Evaluate seasonal pricing opportunities.

### 4. Improve customer engagement

- Encourage customers to share special requests.
- Improve communication before arrival.
- Study customer preferences and booking behavior.

### 5. Improve hotel-specific strategies

- Focus on City Hotel's larger booking volume.
- Study Resort Hotel's higher average booking value and longer stays.
- Develop different pricing and marketing strategies for each hotel type.

### 6. Monitor business KPIs

Hotels should regularly monitor:

- Total bookings.
- Cancellation rate.
- Completed booking rate.
- Average Daily Rate (ADR).
- Average booking value.
- Estimated room revenue.
- Revenue by market segment.
- Monthly demand.
- Average stay duration.

# 10. Project Limitations

1. The analysis uses historical data from 2015–2017, so current hotel market conditions may differ.
2. Potential revenue is an estimate based on ADR and stay duration.
3. Actual profit cannot be calculated without expenses, commissions, taxes, and operating costs.
4. Cancellation patterns show associations, not proven causes.
5. Some categories have very small booking counts.
6. Extreme ADR values were retained and may influence averages and statistical tests.
7. Statistical significance does not always indicate practical business importance.

# 11. Final Conclusion

The Hotel Booking & Revenue Optimization Analysis provided useful insights into hotel booking behavior, cancellation patterns, customer types, market segments, and revenue performance.

The analysis found that City Hotel received more bookings and generated higher total estimated room revenue, while Resort Hotel achieved a higher booking success rate, longer average stays, and higher average booking value.

August was the strongest month for booking demand and estimated revenue. Online TA was the largest contributor to estimated room revenue but also showed a high cancellation rate.

Statistical testing identified significant associations between cancellation behavior and market segment, deposit type, and customer type. Correlation analysis also identified relationships between lead time, ADR, special requests, and estimated revenue.

Overall, this project demonstrates how Python-based data analytics can help hotels understand customer behavior, monitor performance, identify business risks, and make more informed decisions.

**The main goal of this project was not just to analyze data, but to convert data into meaningful business insights and practical recommendations.**

---

# 12. Tools and Libraries Used

| Tool / Library   | Purpose                              |
| ---------------- | ------------------------------------ |
| Python           | Main programming language            |
| Pandas           | Data cleaning and analysis           |
| NumPy            | Numerical calculations               |
| Matplotlib       | Data visualization                   |
| Seaborn          | Statistical visualizations           |
| SciPy            | Statistical testing                  |
| Jupyter Notebook | Development and analysis environment |
| Kaggle           | Dataset source                       |

**Project Status:** Practical data cleaning, EDA, business analysis, visualization preparation, and statistical analysis completed. Final report prepared using the results shared during the project.
