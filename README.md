# Flipkart Sales: Exploratory Data Analysis

An EDA of 1,000 Flipkart-style order lines, asking where the revenue comes from and whether price, category, payment mode, season and satisfaction behave as retail teams tend to assume.

> **Note:** the data appears to be synthetic (see [Limitations](#limitations)). Treat this project as a demonstration of method, not as evidence about Flipkart’s business.

## Dataset

`flipkart_sales.csv`: 1,000 rows × 9 columns, one row per order of one product, covering 12 Feb 2024 to 9 Feb 2025.

| Column | Description |
|---|---|
| `Order ID` | Unique order identifier |
| `Product Name` | One of 25 products |
| `Category` | Electronics, Clothing, Books, Beauty, Home & Kitchen |
| `Price (INR)` | Unit price |
| `Quantity Sold` | Units in the order (1–5) |
| `Total Sales (INR)` | Price × Quantity |
| `Order Date` | Date of order |
| `Payment Method` | UPI, Wallet, Debit Card, Credit Card, COD, Net Banking |
| `Customer Rating` | 1.0–5.0 |

There are no missing values or duplicate order IDs, and all six integrity checks pass.

## Analysis structure

The notebook answers 18 business questions, each as question → code → chart → interpretation.

| Block | Questions | Focus |
|---|---|---|
| Univariate | Q1.1–Q1.5 | Order value, price, quantity, rating, category share |
| Bivariate | Q2.1–Q2.5 | Price vs quantity, category performance, payment mode, ratings |
| Multivariate | Q3.1–Q3.4 | Category × price tier, payment preference, revenue concentration |
| Temporal | Q4.1–Q4.4 | Monthly, weekly and seasonal patterns in demand and ratings |

Engineered features include month, quarter, day of week, weekend flag, price tier, units band and revenue share. Price tiers are Budget (< ₹10K), Mid (₹10–25K), Premium (₹25–40K) and Luxury (₹40K+).

Group differences are checked with permutation tests (ANOVA F and chi-square), so SciPy is not needed.

## Key findings

- Total revenue is ₹7.52 Cr. The median order is ₹57.4K against a mean of ₹75.2K.
- The top 10% of orders bring 26.7% of revenue, and the top 20% bring 46.1%.
- The Premium tier contributes 41.0% of revenue from 31.5% of orders.
- Electronics leads on revenue (₹1.73 Cr, 23.0%) and order count (217).
- 64% of orders contain three or more units.
- The average rating is 3.01, and 46.9% of orders are rated below 3.
- No significant effect was found for payment method or weekday on order value, or for price tier or category on rating.

## Limitations

- Price is not tied to product: a Hair Dryer ranges from about ₹140 to ₹49,562.
- Category, payment mode, quantity and rating are close to uniformly distributed.
- Non-significant results may reflect the file rather than real customer behaviour.
- There is no cost, discount, return, customer or location data, so profitability and loyalty cannot be studied.
- About 13 months of data (two of them partial) is too little to test seasonality properly.

## How to run

1. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
2. Place `flipkart_sales.csv` beside the notebook, in `data/`, or in the parent folder.
3. Open the notebook and run all cells:
   ```bash
   jupyter notebook Flipkart_Sales_EDA.ipynb
   ```

The last cell writes `flipkart_sales_enriched.csv`, the dataset with the engineered features added. Permutation tests use seed 42.

## Project files

```
├── Flipkart_Sales_EDA.ipynb
├── flipkart_sales.csv
└── README.md
```

## Author

Sanchyan Sengupta
