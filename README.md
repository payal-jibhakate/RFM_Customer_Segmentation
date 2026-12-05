# RFM Customer Segmentation

Segmenting 1000 e-commerce customers using RFM analysis (Recency, Frequency, Monetary) in Python.

## Business Problem
A business can't treat all customers the same. This project finds who the best customers are, who is about to leave, and who is not worth a discount.

## Data
Simulated dataset (not real company data) with 1000 customers and 3 months of daily purchases (Sep to Nov 2026).

| Column | Meaning |
|---|---|
| customer_id | Unique customer |
| date | Purchase date |
| spend_amount | Amount spent |

## Method
1. Generated the dataset with Python (pandas, numpy)
2. Built an RFM table per customer:
   - Recency = snapshot date minus latest purchase date
   - Frequency = number of purchases
   - Monetary = total spend
3. Scored each metric from 1 to 5 using quintiles (5 = best)
4. Mapped scores to 7 segments with business rules: Champions, Loyal, New Customers, Potential Loyalists, Need Attention, At Risk, Lost

## Key Insights
- Champions are 20.4% of customers but bring 34.9% of revenue
- At Risk customers are 15.6% of customers and hold 418,160 of revenue (18.7%) that can still be saved
- Lost customers are 24.4% of customers but only 9.6% of revenue

## Recommended Actions
| Segment | Action |
|---|---|
| Champions | Reward, early access, no discount |
| Loyal | Loyalty points, ask for reviews |
| New Customers | Welcome offer for a second purchase |
| At Risk | Win-back coupon |
| Lost | Low-cost email only |

## Charts
![Customers per segment](images/customers_per_segment.png)
![Revenue per segment](images/revenue_per_segment.png)

## Tools
Python, pandas, numpy, matplotlib, Jupyter Notebook

## Limitations
- Data is simulated, so the numbers show the method, not real business results
- RFM ignores product, returns and customer details

## Folder Structure
- `data/` : dataset and RFM output files
- `notebooks/` : RFM_Analysis.ipynb
- `images/` : charts
