# Swiggy order quality and refund analyzer

Which orders should a support team review first? This student case study uses order delays, wrong or missing items, refund deadlines and escalations to produce a review queue. The dataset is for coursework. The results describe the exercise only.

[Open the notebook](Swiggy_Order_Quality_Refund_Analyzer.ipynb)

## Results from the case dataset

The full report contains 5,000 distinct order IDs. The urgent queue contains **745 orders (14.9%)**, including 53 critical and 692 high-priority cases. A support lead could start with the 53 critical cases, then review the remaining 692 by reason and city.

| Priority | Orders |
| --- | ---: |
| P0 Critical | 53 |
| P1 High | 692 |
| P2 Medium | 3,020 |
| P3 Low | 552 |
| No Issue | 683 |

![Orders by priority](images/priority_distribution.png)

## Where should support teams focus?

Ahmedabad had the highest urgent share at **19.29%** (38 of 197). Mumbai had the most urgent orders at **134** out of 901. Use the counts to plan staffing and the rates to investigate patterns. Ahmedabad has the smallest sample, so check additional periods before drawing conclusions.

![Urgent order rates by city](images/city_urgent_rate.png)

## Method

- Load orders, customers, restaurants, refund requests, complaints, support tickets and operations notes from CSV, XLSX, JSON and text files.
- Standardize amounts, dates and status labels. Check for missing parent records. For example, the exercise includes 35 refund records without a matching order.
- Aggregate tickets and complaints by order ID before joining. The supplied refund data has one row per refund order ID. Check that assumption again for new inputs.
- Flag deliveries more than 10 minutes late and mark delays above 30 minutes as very late. Flag refunds taking more than 7 days. For missing completion dates, the analysis uses the latest request date in the dataset as its reference date.
- Use a restaurant issue score and order-level rules to assign priorities. P0 requires a very late or wrong order, a refund deadline breach and an angry complaint or escalated ticket.

## Run the notebook

Open it in Google Colab with pandas, NumPy, openpyxl Matplotlib and ipywidgets. Supply an authorized copy of `swiggy_order_quality_refund_dataset.zip` when prompted. The archive is separate from the repository. The folder `swiggy_order_quality_refund_dataset` should contain `orders.csv`, `customers.csv`, `restaurants.csv`, `support_tickets.csv`, `customer_complaints.json`, `refund_requests.xlsx` and `operations_notes.txt`.

Run the cells in order. Filter by order ID, priority or city. Check the files in `swiggy_final_reports/`.

- `final_order_issue_report.csv` includes the full order list.
- `urgent_action_required_report.csv` includes the P0 and P1 cases.

## Limits

The queue identifies cases for investigation. It does not measure actual revenue recovered, time saved or customer outcomes. Multiple refunds per order would require a separate aggregation rule before joining.
