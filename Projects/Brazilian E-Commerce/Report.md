# Brazilian e-commerce performance
**Olist | Phase 6 business report**  
September 2016 to October 2018 · [Analysis notebook and charts](main.ipynb)

## Executive summary

**Prioritize delivery reliability and investigate complaints about on-time orders separately.** In a sample with one reviewed order per customer, 54.15% of late orders received low ratings, compared with 9.14% of orders delivered on time or early. Yet the larger on-time group accounted for more low ratings in total.

Delivered orders generated **R$13.22 million in product sales**. Health and beauty led by revenue, while bed, bath and table products sold more units than health and beauty. Inventory decisions should consider both volume and value.

## Business objectives

Identify when demand peaked, which categories contributed most to sales, how frequently customers returned and where delivery performance may warrant investigation.

## Key performance indicators

| Measure | Result | Basis |
|---|---:|---|
| Orders | 99,441 | All recorded statuses |
| Delivered | 96,478 (97.02%) | All orders |
| Canceled | 625 (0.63%) | All orders |
| Recorded product value of canceled orders | R$95,235.27 | 461 of 625 canceled orders had item prices |
| Delivered product sales | R$13,221,498.11 | 110,197 delivered items excluding freight |
| Average delivered order | R$137.04 | Product sales divided by delivered orders |
| Freight charges | R$2,198,275.64 | Delivered items |
| Repeat purchasers | 2,801 (3.00%) | 93,358 customers with delivered orders |
| Late deliveries | 7,826 (8.11%) | 96,447 valid delivery timelines |
| Delivery time | 10.22 days median | Mean 12.56 days, 90th percentile 23.10 days |
| Average review | 4.09 out of 5 | 98,410 unique review IDs |

Product sales measure merchandise value. Calculating profit or delivery expenses would require additional cost data.

## Final metrics by order status

| Recorded status | Orders | Share of orders | Recorded items | Orders without item records | Recorded product value |
|---|---:|---:|---:|---:|---:|
| **All orders** | 99,441 | 100.00% | 112,650 | 775 | R$13,591,643.70 |
| Delivered | 96,478 | 97.02% | 110,197 | 0 | R$13,221,498.11 |
| Shipped | 1,107 | 1.11% | 1,185 | 1 | R$150,727.44 |
| Invoiced | 314 | 0.32% | 359 | 2 | R$61,526.37 |
| Processing | 301 | 0.30% | 357 | 0 | R$60,439.22 |
| Approved | 2 | <0.01% | 3 | 0 | R$209.60 |
| Created | 5 | 0.01% | 0 | 5 | Unknown |
| Unavailable | 609 | 0.61% | 7 | 603 | R$2,007.69 |
| Canceled | 625 | 0.63% | 542 | 164 | R$95,235.27 |

Each order appears once under its recorded status. One order can contain several items. Product value sums available item prices across statuses, excluding freight. Only the delivered row counts toward delivered sales. Percentages are rounded.

**Approval and cancellation.** The approved row counts orders still marked `approved`. Across all statuses, 112,635 items had a recorded approval date. Among them, 112,093 (99.52%) had no cancellation and 542 (0.48%) were canceled.

**Of 625 canceled orders**, 461 (73.76%) had recorded item prices averaging R$206.58 per order. The remaining 164 (26.24%) had no item rows. Their value is unknown. The recorded R$95,235.27 measures canceled product value. Actual financial loss is unknown.

### All eight order statuses and cancellation coverage

![Order counts, item counts, recorded product value and cancellation coverage by status](delivery-outcomes.png)

The delivered bars use each column total. The seven smaller statuses use a separate scale for readability. Order shares use all 99,441 orders. Created orders have no recorded product value.

## Delivered sales and cancellations

![Delivered product value R$13,221,498.11 and canceled product value R$95,235.27](product-value.png)

**Canceled orders contained R$95,235.27 in recorded product value**, excluding freight. This measures potential sales associated with cancellations. The dataset cannot establish how much money the business actually lost.

| Cancellation measure | Result |
|---|---:|
| Orders with recorded prices | 461 of 625 (73.76%) |
| Priced items in those orders | 542 |
| Average product value per priced order | R$206.58 |
| Orders with unknown product value | 164 (26.24%) |

The calculation matches canceled order IDs to item records and adds each item's price once. It leaves the 164 unknown amounts out of both the total and the average. The R$95,235.27 is already excluded from delivered product sales and should not be subtracted again.

To estimate actual financial loss, reconcile cancellations with refunds, retained fees, costs incurred or avoided, and any replacement purchases. Start by recovering the missing item records for the 164 orders.

**Refunds.** All nine source files lack fields for refund status, amount and date. The 625 canceled orders establish how many cancellations occurred. The number of customers refunded and the amount returned are unknown.

### What happened to approved items?

Among 112,635 items with recorded order approval:

| Item status | Items | Percentage |
|---|---:|---:|
| 🟢 Not canceled | 112,093 | 99.52% |
| 🔴 Canceled | 542 | 0.48% |
| **Total approved items** | **112,635** | **100%** |

![Of 112,635 items with recorded approval, 112,093 had no cancellation and 542 were canceled.](approved-items.png)

All 542 recorded canceled items belonged to orders with an approval timestamp. They represented **0.48% of 112,635 items with recorded approval**. Of the 112,093 without a cancellation, 110,182 were delivered and 1,911 had other statuses. A further 15 delivered items lacked an approval timestamp, bringing total delivered items to 110,197.

The 0.63% order cancellation rate counts whole orders. The 0.48% above counts individual items with recorded approval. The 164 canceled orders without item rows have unknown quantities.

## Delivery and customer experience

Phase 4 averaged scores within each reviewed order. Phase 5 excluded orders linked to repeated review IDs and randomly selected one eligible reviewed order per customer. A low rating means an order average of two stars or less.

| Timing | Phase 4 reviewed orders | Mean score | Phase 5 low ratings | Low rating share |
|---|---:|---:|---:|---:|
| Late | 7,661 | 2.57 | 4,008 of 7,401 | 54.15% |
| On time or early | 88,140 | 4.29 | 7,744 of 84,699 | 9.14% |

The chi-square test found evidence of an association between timing and low ratings (χ² = 12,383.80, p < 0.001). The gap was about 45 percentage points. Product quality, seller service and differences in who leaves feedback could also contribute. The analysis cannot establish causation.

**What counts as late?** Of the 7,826 orders flagged by timestamp, 1,292 arrived on the estimated calendar date. If the promise covered the entire day, 6,534 of 96,447 orders would count as late (6.77%). The review comparisons above use the timestamp definition.

Delivery times had a long right tail (skewness 3.83, excess kurtosis 39.31). In a separate sample of one eligible order per customer across three states, delivery averaged 8.76 days in SP, 12.01 in MG and 15.29 in RJ. The Kruskal–Wallis test found evidence of differences across the distributions (H = 7,530.88, p < 0.001). It cannot identify which pairs differ or whether orders missed their promises.

A binomial model gave a **21.81% chance of at least three delays in 20 orders**, assuming independent deliveries with the same observed delay probability. Weather and shared routes can cause delays to occur together.

## Demand and product performance

November 2017 led with 7,544 purchases across all statuses and R$987,765.37 in delivered product sales attributed to purchase month. Monday recorded the most orders (16,196), and Saturday the fewest (10,887). The data do not establish the cause of the November peak.

| Category | Delivered units | Distinct orders | Product sales | Mean item price |
|---|---:|---:|---:|---:|
| Health and beauty | 9,465 | 8,647 | R$1,233,131.72 | R$130.28 |
| Watches and gifts | 5,859 | 5,495 | R$1,166,176.98 | R$199.04 |
| Bed, bath and table | 10,953 | 9,272 | R$1,023,434.76 | R$93.44 |

The leading product by volume sold 520 units. The leading seller generated R$226,987.93 across 1,124 distinct delivered orders. The Phase 4 ranking tables include both IDs.

The median delivered item cost R$74.90, compared with a mean of R$119.98 and standard deviation of R$182.30. The normality test gave p < 0.001. A screen for prices more than three standard deviations from the mean flagged 1,930 items. The analysis retained them because expensive products can be legitimate.

## Buyers, payments and freight

- **Repeat purchases.** Among buyers with delivered orders, 90,557 bought once. Recent buyers had less time to return. The 3.00% repeat share cannot establish lifetime loyalty or churn.
- **Geography.** SP led with 40,302 unique customers across all statuses. PB and RR both averaged R$43.09 in freight per delivered item after rounding. PB ranked first before rounding. RR had 46 items compared with 586 in PB.
- **Freight and price.** Pearson correlation was 0.413 and Spearman correlation was 0.434 for delivered items (both p < 0.001). Higher-priced items tended to carry higher freight charges. Weight, distance and product mix could contribute.
- **Cancellations.** August 2018 had 84 cancellations in 6,512 orders (1.29%). October 2018 had four in four orders. The August count makes it a useful starting point for investigating operational issues.

### How many customers used each payment method?

Across all order statuses, **74,092 of 96,095 customers with a payment record (77.10%) used a credit card**. One installment was the most common choice among credit card payments with positive installment counts (25,455 payment records).

| Payment method | Unique customers | Unique orders | Payment records |
|---|---:|---:|---:|
| Credit card | 74,092 | 76,505 | 76,795 |
| Boleto (Brazilian payment slip) | 19,290 | 19,784 | 19,784 |
| Voucher | 3,760 | 3,866 | 5,775 |
| Debit card | 1,513 | 1,528 | 1,529 |
| Unknown method | 3 | 3 | 3 |
| **All methods** | **96,095** | **99,440** | **103,886** |

Customers are counted by `customer_unique_id` after linking payments to orders and orders to customers. A customer who used both a credit card and a voucher appears in both rows and counts once in the overall total. An order paid using two methods also appears in both rows.

## Recommended actions

| Priority | Proposed action | How to judge progress |
|---|---|---|
| 1. Clarify delivery promises | Confirm the promise shown at checkout. Compare same-day timestamp misses with arrivals on later dates. | Track both late rates and the low rating share in each group. |
| 2. Investigate long waits | Compare RJ routes with similar seller origins and product mixes. Review on-time complaints separately. | Track median and 90th-percentile delivery days, missed promises and low ratings. |
| 3. Test repeat-purchase outreach | Randomly offer a reminder to some first-time buyers and keep a comparison group. | Compare the share placing a second delivered order within 90 days, allowing both groups the full window. |
| 4. Plan stock by units and value | Review high-volume products alongside high-revenue categories before peak periods. | Track units and sales separately. Collect stockout records to assess availability. |

These proposals have yet to be tested.

## Dataset and methods

Nine Olist tables cover customers, geolocation, orders, items, payments, reviews, products, sellers and category translations. The project identified 96,096 unique customers, 3,095 sellers and 32,951 products.

- Removed 261,831 exact geolocation duplicates, leaving 738,332 rows. Standardized dates, text and ZIP prefixes. Preserved unknown dates and product measurements.
- Retained 99,224 review rows for order relationships. Used one row per review ID for the overall score.
- Verified that sales joins preserved all 112,650 item rows. Analyzed payments and reviews separately to avoid inflating sales.
- Excluded missing or invalid customer delivery timelines. A carrier handoff before approval alone did not disqualify a delivery.
- Treated boundary months cautiously. Delivered sales by purchase month end in August 2018. Recorded orders continue through October 2018.
- Used pandas and NumPy for calculations, Matplotlib and Seaborn for charts, and SciPy for statistical analysis. Tests are exploratory. Shared sellers, orders and routes can weaken independence assumptions. Very small p-values displayed as zero are reported as p < 0.001.

## Conclusion

Confirming the delivery promise is the first decision. The definition changes the measured late rate by about 1.34 percentage points. Once confirmed, the business can evaluate delivery improvements against customer ratings while separately investigating the larger number of low ratings on orders that arrived on time.
