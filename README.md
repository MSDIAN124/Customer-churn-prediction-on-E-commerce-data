# Customer Churn Analysis: E-commerce Sales 

An exploratory analysis of e-commerce orders in 2026, followed by a cautious churn model. The project tests four hypotheses about revenue, order value, seasonality and churn, and reports the model's limits honestly.

## Status

Version 2. This version replaces the earlier rule-based churn label and the earlier accuracy-based claims. Several results are pending a re-run after one customer was excluded (see "Pending Items").

## Key Findings

- **Revenue concentration:** Electronics produces 62.9% of category revenue (₹5.87 crore of ₹9.35 crore).
- **Order value:** Electronics has an average order of ₹1,01,466, against ₹8,566 for Apparel and ₹11,475 for Beauty.
- **Churn definition:** Cutoff 1 May 2026, with churn defined as no order in the following 90 days. 106 of 345 customers (30.7%) churned.
- **Model performance:** Accuracy equals the baseline (69.6%), so accuracy alone does not show skill. Cross-validated ROC-AUC is about 0.66, a weak but real signal.
- **Main driver:** Purchase frequency. Customers with one order churn at 43%, against 8% for customers with five or more orders.
- **Recency:** Adds no signal to the model.
- **Tenure:** Single-order customers are newer on average. After 60 days, the frequency effect remains: single-order customers churn at about twice the rate of repeat buyers.

## Data Coverage Warning

The data has almost no orders between mid-August and the end of November (4 orders in October, 1 in December, none in September or November). From mid-August onwards, about 96% of rows have a blank Product. Trends and product results after July should not be interpreted without checking the source data.

## Dataset

- 2,000 rows and 21 columns in the source sheet; the first 10 columns are used.
- Date format: month/day/year (verified).
- Customer C000 (26 orders, outlier value) is excluded. Analysis uses 1,974 orders from 415 customers.
- Currency: Indian Rupees (₹).

The data file is in [`data/e-commerce_dataset.csv`](data/e-commerce_dataset.csv).

## Method

1. **Cleaning:** Remove ₹ and commas from Revenue and Profit, parse dates with an explicit format, log any dropped rows, and exclude C000.
2. **Exploration:** Monthly revenue, category revenue and order value, customer segments, and profit by product.
3. **Churn label:** Features use only orders up to the cutoff. Churn is defined by absence of orders in the 90-day observation window that follows.
4. **Cutoff choice:** Several cutoffs and windows were tested. The 1 May cutoff with a 90-day window was chosen because its window lies inside the dense data period and gives a churn rate in a trainable range. This choice was partly made after viewing churn rates, so it is reported as a snapshot, not a settled result.
5. **Modelling:** Logistic regression with standardised features, balanced class weights, and an 80/20 split. Feature sets compared with 5-fold stratified cross-validation.

## Results Summary

| Feature set | ROC-AUC (5-fold CV) |
|---|---|
| Recency + Frequency | 0.661 |
| Recency + Frequency + Monetary | 0.661 |
| Recency + Frequency + Avg_Order_Value | 0.668 |
| All four features | 0.660 |
| Frequency only | 0.675 |
| Tenure only | 0.615 |
| Frequency + Tenure | 0.681 |

Single-split test (n = 69, four features): accuracy 69.6%, precision 50.0%, recall 95.2%, F1 65.6%, ROC-AUC 0.757. The single-split AUC is less stable than the cross-validated figure and is not used as the headline result.

## Hypotheses

| Hypothesis | Status |
|---|---|
| H1: Revenue concentrated in few categories | Supported |
| H2: Electronics earns through high order value | Supported, with volume also contributing |
| H3: Revenue varies meaningfully by month | Inconclusive (data gap) |
| H4: Infrequent and recently inactive customers churn more | Partially supported (frequency only) |

## Limitations

- Small sample: 345 customers in the churn analysis, 69 in the test set.
- One cutoff and one window; the cutoff was partly chosen after viewing churn rates.
- Data gap from September to November and blank product names after mid-August.
- Frequency and tenure overlap, so the model cannot fully separate a new-customer effect from a loyalty effect.
- Model is for ranking and prioritisation, not for automated decisions.

## Pending Items

These results were produced before C000 was excluded and must be re-run before use:

- Regional revenue ranking
- Top products by profit
- Repeat versus new customer segments and the customer-type consistency check

## Project Structure

```
churn-analysis-ecommerce/
├── README.md
├── requirements.txt
├── data/
│   └── e-commerce_dataset.csv
├── notebooks/
│   └── churn_analysis.ipynb
├── images/
│   ├── monthly_revenue.png
│   ├── category_revenue.png
│   ├── region_revenue.png
│   ├── top_products_profit.png
│   ├── customer_segments.png
│   ├── churn_distribution.png
│   └── confusion_matrix.png
└── report/
    └── Customer_Churn_Analysis_Report_v2.docx
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/churn_analysis.ipynb
```

Run the notebook from top to bottom. Charts are saved to the `images/` folder. Running from inside `notebooks/` keeps the relative paths correct.

## Requirements

pandas, numpy, matplotlib, seaborn, scikit-learn

## Author

Mukesh Samarit
Aspiring Data Analyst
