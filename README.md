# 🛒 Amazon Sales Analysis Using SQL

## 📌 Project Overview

The primary objective of this project is to analyze Amazon sales data and uncover key business insights that influence sales performance across different branches. Through data cleaning, feature engineering, and exploratory data analysis (EDA), this project helps identify trends in product sales, customer behavior, revenue generation, and branch performance.

---

## 🎯 Business Objectives

- Analyze product line performance across branches.
- Identify sales trends and revenue drivers.
- Understand customer purchasing behavior.
- Evaluate branch-wise performance.
- Discover factors affecting profitability and customer satisfaction.
- Support data-driven business decisions through SQL analytics.

---

## 📊 Dataset Information

The dataset contains **1,000 sales transactions** from **three Amazon branches** located in:

- Mandalay
- Yangon
- Naypyitaw

The dataset consists of **17 columns** and **1000 rows**.

### Dataset Schema

| Column | Description | Data Type |
|----------|-------------|------------|
| invoice_id | Invoice of the sales made | VARCHAR(30) |
| branch | Branch at which sales were made | VARCHAR(5) |
| city | Location of the branch | VARCHAR(30) |
| customer_type | Type of customer | VARCHAR(30) |
| gender | Gender of customer making purchase | VARCHAR(10) |
| product_line | Product line sold | VARCHAR(100) |
| unit_price | Price of each product | DECIMAL(10,2) |
| quantity | Quantity sold | INT |
| VAT | Value Added Tax | FLOAT(6,4) |
| total | Total purchase amount | DECIMAL(10,2) |
| date | Purchase date | DATE |
| time | Purchase time | TIMESTAMP |
| payment_method | Payment method used | VARCHAR(20) |
| cogs | Cost of Goods Sold | DECIMAL(10,2) |
| gross_margin_percentage | Gross Margin Percentage | FLOAT(11,9) |
| gross_income | Gross Income | DECIMAL(10,2) |
| rating | Customer Rating | FLOAT(2,1) |

---

# 📈 Analysis Categories

## 1️⃣ Product Analysis

The goal is to understand:

- Best-performing product lines
- Underperforming product lines
- Product revenue contribution
- Product popularity among customers

---

## 2️⃣ Sales Analysis

The goal is to analyze:

- Monthly revenue trends
- Peak sales periods
- Branch performance
- Revenue generation patterns
- Sales effectiveness

---

## 3️⃣ Customer Analysis

The goal is to identify:

- Customer segments
- Customer purchasing behavior
- Customer profitability
- Gender distribution
- Customer satisfaction through ratings

---

# ⚙️ Project Workflow

## Step 1: Data Wrangling

Data cleaning and validation process:

### Tasks Performed

- Built database schema
- Created sales table
- Imported dataset
- Checked for NULL values
- Applied NOT NULL constraints
- Validated data consistency

---

## Step 2: Feature Engineering

New features were created from existing columns to improve analysis.

### Added Columns

### timeofday

Categorizes transactions into:

- Morning
- Afternoon
- Evening

Purpose:

Determine which time period generates the highest sales.

---

### dayname

Extracts day names from transaction dates.

Examples:

- Monday
- Tuesday
- Wednesday
- Thursday
- Friday
- Saturday
- Sunday

Purpose:

Identify busiest days for each branch.

---

### monthname

Extracts month names from transaction dates.

Examples:

- January
- February
- March

Purpose:

Analyze monthly revenue and profit trends.

---

## Step 3: Exploratory Data Analysis (EDA)

Performed SQL-based exploratory analysis to answer business questions and generate actionable insights.

---

# 📌 Business Questions Answered

### General Analysis

1. What is the count of distinct cities in the dataset?
2. For each branch, what is the corresponding city?
3. What is the count of distinct product lines?

---

### Product Analysis

4. Which payment method occurs most frequently?
5. Which product line has the highest sales?
6. Which product line generated the highest revenue?
7. Which product line incurred the highest VAT?
8. Which product line is most frequently associated with each gender?
9. What is the average rating for each product line?
10. For each product line, classify sales as "Good" or "Bad" based on average performance.

---

### Sales Analysis

11. How much revenue is generated each month?
12. Which month recorded the highest Cost of Goods Sold (COGS)?
13. Which city generated the highest revenue?
14. Which branch exceeded the average quantity sold?
15. Count sales occurrences by time of day across weekdays.

---

### Customer Analysis

16. Which customer type contributes the highest revenue?
17. Which city has the highest VAT percentage?
18. Which customer type pays the highest VAT?
19. What is the count of distinct customer types?
20. What is the count of distinct payment methods?
21. Which customer type occurs most frequently?
22. Which customer type has the highest purchase frequency?
23. What is the predominant customer gender?
24. How are genders distributed across branches?
25. At what time of day are ratings highest?
26. Which time of day receives the highest ratings per branch?
27. Which day of the week has the highest average rating?
28. Which day of the week has the highest average rating for each branch?

---

# 🛠️ Technologies Used

- SQL
- MySQL
- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis (EDA)

---

# 📂 Project Structure

```
Amazon-Sales-Analysis/
│
├── Dataset/
│   └── amazon_sales.csv
│
├── SQL Scripts/
│   ├── create_database.sql
│   ├── create_table.sql
│   ├── feature_engineering.sql
│   └── business_queries.sql
│
├── Results/
│   └── analysis_outputs.sql
│
└── README.md
```

---

# 🚀 Key Outcomes

✅ Identified top-performing product lines

✅ Discovered revenue-generating branches

✅ Analyzed customer purchasing behavior

✅ Evaluated sales trends across time periods

✅ Generated business insights using SQL

✅ Improved understanding of customer satisfaction and profitability

---

## 👨‍💻 Author

**Thirupathi Erra**

Data Analyst | Data Scientist | SQL Enthusiast
