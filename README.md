# Customer Churn Prediction – E-commerce Sales

Predicting which customers are likely to churn using transaction-level e-commerce data, so a business can focus retention efforts on the customers who need them most.

## Project Overview

- **Goal:** Identify high-risk churn customers and rank them by churn probability.
- **Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn
- **Model:** Logistic Regression with feature scaling

## Dataset

- 2,000 order records with 10 main columns: `Order_ID`, `Order_Date`, `Customer_ID`, `Customer_Type`, `Product`, `Category`, `Region`, `Quantity`, `Revenue`, `Profit`
- 416 unique customers (330 repeat, 86 new)
- `Revenue` and `Profit` were cleaned by removing the ₹ symbol and commas, then converted to numeric values.

Data file: [`data/e-commerce_dataset.csv`](data/e-commerce_dataset.csv)

## Churn Definition

Churn is defined with a business rule applied at the customer level:

```
Churned = 1  if  Recency >= 180 days  AND  Frequency < 5  AND  Monetary < ₹1,00,000
Churned = 0  otherwise
```

Result: **97 churned** and **319 not churned** customers.

## Approach

1. **Data cleaning:** Standardized currency fields, converted dates, and removed unused columns.
2. **Feature engineering:** Built customer-level features: `Recency`, `Frequency`, `Monetary`, and `Avg_Order_Value`.
3. **Train/test split:** 80% training (332 customers), 20% testing (83 customers), stratified on the churn label.
4. **Scaling:** `StandardScaler` was fitted on the training set and applied to the test set. This stopped the predicted probabilities from saturating at 0 or 1.
5. **Modeling:** Logistic Regression with `max_iter=1000`.
6. **Risk scoring:** Each customer received a churn probability, and the top 20 highest-risk customers were listed.

## Results

On the first model (before scaling), the test set showed:

| Metric    | Score  |
|-----------|--------|
| Accuracy  | 98.80% |
| Precision | 98.80% |
| Recall    | 100.00% |

## Key Business Insights

- **Repeat customers** make up about 79% of all customers.
- **Pune** is the top revenue region (₹1,67,70,134), and **Bangalore** is the lowest (₹1,22,71,524).
- **Electronics** is the top revenue category (₹6,01,51,309).
- **Phone** is the most profitable product (₹1,49,238), followed by **Laptop** (₹1,47,660).

## Limitations

The churn label was created with a rule that uses the same features given to the model (Recency, Frequency, Monetary). Because of this, the very high accuracy shows that the model learned the rule. It does not show that the model can predict real future churn. The next step is to train the model on actual churn outcomes, such as whether a customer returned within a set time window after their last purchase.

## Project Structure

```
churn-prediction-ecommerce/
├── README.md
├── requirements.txt
├── data/
│   └── ecommerce_dataset.csv
├── notebooks/
│   └── churn_analysis.ipynb
└── images/
    ├── monthly_revenue.png
    ├── category_revenue.png
    ├── customer_segments.png
    ├── region_revenue.png
    ├── top_products_profit.png
    └── churn_distribution.png
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/churn_analysis.ipynb
```

Run all cells from top to bottom. Charts will be saved to the `images/` folder.

## Author

Mukesh Samarit
Aspiring Data Analyst
