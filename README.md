# Customer Shopping Behavior Analysis

## Overview

This project analyzes customer shopping behavior using transactional data from **3,900 purchase records** across different product categories.

The objective of this project is to understand customer spending patterns, purchasing behavior, subscription trends, product preferences, and customer segments. The analysis was performed using **Python for data preparation and EDA, SQL for business analysis, and Power BI for interactive visualization**.

The insights generated from this project help businesses make data-driven decisions related to marketing strategies, customer retention, product positioning, and subscription growth.

---

## Dataset

**Dataset Name:** Customer Shopping Behavior Dataset

**Dataset Description:**

The dataset contains customer transaction details, demographic information, and shopping behavior attributes.

**Dataset Size:**

* Rows: 3,900
* Columns: 18
* Missing Values: 37 missing values in the `Review Rating` column

**Key Features:**

### Customer Information

* Customer Age
* Gender
* Location
* Subscription Status

### Purchase Information

* Item Purchased
* Category
* Purchase Amount
* Season
* Size
* Color

### Shopping Behavior

* Discount Applied
* Promo Code Used
* Previous Purchases
* Frequency of Purchases
* Review Rating
* Shipping Type

---

## Tools & Technologies Used

### Python

* Pandas – Data loading and manipulation
* NumPy – Numerical operations
* Matplotlib / Seaborn – Data visualization
* Jupyter Notebook – Data analysis environment

### SQL (MySQL)

* Data querying
* Business analysis
* Aggregations and filtering
* Customer segmentation

### Power BI

* Interactive dashboard creation
* KPI visualization
* Business reporting

---

## Project Workflow

## 1. Data Loading & Exploration (Python)

* Imported the dataset using Pandas.
* Checked dataset structure using `info()`.
* Generated statistical summaries using `describe()`.
* Analyzed data types, distributions, and initial patterns.

---

## 2. Data Cleaning & Feature Engineering

Data preprocessing was performed to prepare the dataset for analysis.

Steps performed:

* Handled missing values in the `Review Rating` column using category-wise median imputation.
* Standardized column names into snake_case format.
* Created new features:

  * `age_group` – customer segmentation based on age ranges.
  * `purchase_frequency_days` – converted purchase frequency into numerical values.
* Removed redundant columns after checking relationship between discount and promotional features.
* Loaded the cleaned dataset into the database for SQL analysis.

---

## 3. SQL Business Analysis

SQL queries were performed to answer important business questions.

Analysis performed:

* Revenue comparison by gender
* Identifying high-spending discount users
* Finding top-rated products
* Comparing Standard vs Express shipping performance
* Analyzing subscribers vs non-subscribers
* Finding discount-dependent products
* Customer segmentation:

  * New Customers
  * Returning Customers
  * Loyal Customers
* Finding top products within each category
* Analyzing repeat buyers and subscription behavior
* Revenue contribution by age groups

---

## 4. Power BI Dashboard

An interactive Power BI dashboard was developed to present key findings visually.

### Dashboard Features:

* Customer purchase analysis
* Revenue and spending trends
* Category-wise performance
* Customer segmentation insights
* Subscription analysis
* Product performance tracking
* Interactive filters for deeper exploration

---

## Dashboard Preview
[customer_behavior_dashboard.pdf](https://github.com/user-attachments/files/28925209/customer_behavior_dashboard.pdf)

**Power BI File:**
`customer_behavior_dashboard.pbix`

---

## Results & Business Insights

The analysis provided valuable insights into customer behavior and purchasing patterns.

### Key Findings:

* Identified customer groups based on purchasing frequency and loyalty.
* Analyzed the impact of discounts on customer spending.
* Found high-performing products based on sales and ratings.
* Compared revenue contribution across customer demographics.
* Evaluated subscription patterns among repeat customers.

---

## Project Structure

```
Customer-Shopping-Behavior-Analysis/

│
├── Dataset/
│   └── customer_shopping_behavior.csv
│
├── Python/
│   └── Customer_Shopping_Behavior_Analysis.ipynb
│
├── SQL/
│   └── customer_behavior_sql_queries.sql
│
├── PowerBI/
│   └── customer_behavior_dashboard.pbix
│
├── README.md
└── requirements.txt
```

---

## How to Run

### 1. Clone Repository

```bash
git clone https://github.com/Pramod-Kushwaha/customer-shopping-analysis.git
```

### 2. Install Required Python Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Run Python Analysis

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Customer_Shopping_Behavior_Analysis.ipynb
```

Run all cells to perform data cleaning and exploratory analysis.

---

### 4. Run SQL Analysis

* Import the cleaned dataset into your SQL database.
* Execute queries from:

```
customer_behavior_sql_queries.sql
```

---

### 5. Open Power BI Dashboard

* Open:

```
customer_behavior_dashboard.pbix
```

* Refresh the data connection.
* Explore the interactive dashboard.

---

## Author

**Pramod Kushwaha**

GitHub: https://github.com/Pramod-Kushwaha
LinkedIn: https://www.linkedin.com/in/pramod-kushwaha6/
