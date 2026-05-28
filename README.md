# Customer-Level Purchase Behavior Analytics Pipeline

## Project Overview

This project demonstrates an end-to-end customer analytics pipeline that transforms raw retail transactions into customer-level analytical features.

The workflow combines data cleaning, feature engineering, exploratory data analysis, customer segmentation, trend analysis, and customer behavior analysis.

The objective is to construct interpretable customer-level behavioral metrics that support customer understanding, retention analysis, and downstream business decision-making.


## Goal

This project demonstrates an end-to-end pipeline that transforms raw retail transactions into customer-level analytical features using SQL-style aggregation and exploratory analysis in Python.

The emphasis is on customer analytics, feature engineering, behavioral interpretation, and analytical reproducibility rather than predictive modeling.


## Out of Scope

This project intentionally excludes:

* Predictive modeling
* Supervised machine learning
* Campaign uplift estimation
* Revenue forecasting
* Recommendation systems

The focus is descriptive and behavioral analytics.


## Analytical Focus

The project emphasizes:

* Feature correctness
* Business interpretability
* Reproducible analytics workflow
* Customer-level behavioral measurement
* SQL-style aggregation logic implemented in Python


## Dataset

The project uses the Online Retail II dataset.

The raw dataset contains transaction-level records including:

* Invoice number
* Stock code
* Product description
* Quantity
* Invoice date
* Unit price
* Customer ID
* Country

The original dataset represents online retail transactions and serves as the basis for customer-level behavioral aggregation.


## Project Structure

```text
CUSTOMER SEGMENTATION/
│
├── data/
│   └── online_retail_II.csv
│
├── notebooks/
│   ├── 1. data cleaning.ipynb
│   ├── 2. feature_engineering.ipynb
│   ├── 3. exploratory data analysis.ipynb
│   ├── 4. customer segmentation.ipynb
│   ├── 5. trend analysis.ipynb
│   └── 6. customer behavior analysis.ipynb
│
├── outputs/
│   ├── customer_cleaned.csv
│   ├── customer_features.csv
│   ├── customer_trend.csv
│   └── trend_with_segment.csv
│
├── README.md
├── requirements.txt
└── .gitignore
```

# 1. Data Cleaning

## Data Cleaning Design Choice

Two implementation approaches were considered during data cleaning:

Boolean Mask Filtering 

Rows are retained using explicit logical conditions.

Index-Based Deletion

Rows are removed using DataFrame.drop().

### Final Decision

The boolean-mask approach was selected because it is:

* Easier to audit
* More concise
* Less error-prone
* Consistent with common analytics engineering workflows


## Data Cleaning Rules

### Cancelled Invoices

#### Business Meaning

Invoices beginning with the letter "C" represent cancelled transactions.

#### Why Excluded

Cancelled invoices do not correspond to completed purchases and would distort revenue and customer value metrics.


### Non-Positive Quantity

#### Business Meaning

Non-positive quantities generally indicate returns, corrections, or data-entry issues.

#### Why Excluded

These records do not represent genuine purchasing behavior and would bias quantity-based metrics.


### Non-Positive Unit Price

#### Business Meaning

Non-positive prices may indicate accounting adjustments, free items, or pricing errors.

#### Why Excluded

These observations would distort revenue-related calculations.


### Missing Customer ID

#### Business Meaning

Customer-level analytics requires a valid customer identifier.

#### Why Excluded

Transactions without Customer ID cannot be reliably assigned to a customer and therefore cannot be used for customer-level aggregation.


## Data Cleaning Validation

Validation checks were performed after cleaning.

The following conditions were verified:

* No cancelled invoices remain
* No non-positive quantities remain
* No non-positive prices remain
* No missing Customer IDs remain

All validation checks returned zero invalid records.

Output:

```text
outputs/customer_cleaned.csv
```

# 2. Feature Engineering

Customer-level features are constructed from transaction-level data.

Main feature groups include:

## Purchase Scale Features

* C_orders
* C_quantity
* C_revenue

## Activity Features

* active_days
* active_months
* avg_orders_per_month
* lifecycle_months

## Frequency Features

* purchase_frequency

## Recency Features

* recency_days
* lifecycle_days

## Value Features

* avg_order_value
* avg_quantity_per_order

## Product Diversity Features

* unique_products

## Stability Features

* std_order_value
* order_volatility

Output:

```text
outputs/customer_features.csv
```

---

# 3. Exploratory Data Analysis

Exploratory analysis is used to validate engineered features before segmentation.

The analysis examines:

* Distributional shape
* Skewness
* Extreme values
* Feature relationships
* Business plausibility

Key observation:

Most customer metrics exhibit right-skewed distributions, indicating that a relatively small group of customers contributes disproportionately high activity and revenue.


# 4. Customer Segmentation

Customers are segmented using Recency and Frequency dimensions.

Recency and Frequency scores are assigned using quantile-based ranking.

The resulting customer groups are:

* HighR_HighF
* HighR_LowF
* LowR_HighF
* LowR_LowF

These segments represent different levels of engagement and purchasing activity.

A priority flag is also assigned:

* High
* Medium
* Low

The resulting segment information is merged back into the customer-level feature table.


# 5. Trend Analysis

Trend analysis evaluates short-term purchasing direction.

Main steps:

* Aggregate purchases at the customer-month level
* Calculate recent purchasing trend
* Estimate slope of recent activity
* Assign trend direction

Trend categories include:

* up
* down
* flat
* unknown

Trend results are integrated with customer segments to compare behavioral patterns across customer groups.

Outputs:

```text
outputs/customer_trend.csv

outputs/trend_with_segment.csv
```


# 6. Customer Behavior Analysis

This section studies purchasing behavior beyond traditional segmentation.

The analysis includes:

## 6.1 Order Volatility by Segment

Compare purchasing stability across customer segments.


## 6.2 Volatility and Churn Risk

Evaluate whether higher purchase volatility is associated with longer inactivity periods.


## 6.3 Revenue Contribution by Volatility Level

Measure revenue concentration across volatility groups.


## 6.4 Top Revenue Customers

Examine whether high-value customers are disproportionately represented in specific volatility groups.


## 6.5 Last-Day Purchase Intensity

Construct a behavioral feature measuring spending intensity on the customer's most recent purchase day.

This feature complements long-term customer value metrics by capturing short-term purchasing intensity.



# Final Outputs

Important output files:

```text
outputs/customer_cleaned.csv

outputs/customer_features.csv

outputs/customer_trend.csv

outputs/trend_with_segment.csv
```

Among them:

```text
customer_features.csv
```

serves as the primary customer-level analytical dataset.



# Technologies Used

* Python
* pandas
* numpy
* matplotlib
* Jupyter Notebook



# How to Run

1. Install dependencies

```bash
pip install -r requirements.txt
```

2. Place the dataset inside the data folder.

3. Run notebooks sequentially:

```text
1. data cleaning.ipynb

2. feature_engineering.ipynb

3. exploratory data analysis.ipynb

4. customer segmentation.ipynb

5. trend analysis.ipynb

6. customer behavior analysis.ipynb
```

4. Generated datasets will be saved inside the outputs folder.



# Key Takeaway

The project develops a customer-level analytical framework that combines:

* Customer segmentation
* Trend analysis
* Purchase volatility
* Revenue contribution
* Purchase intensity

The resulting feature set provides an interpretable foundation for customer analytics, retention analysis, and future modeling initiatives.
