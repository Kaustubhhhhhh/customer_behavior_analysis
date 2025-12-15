# Customer Shopping Behavior Analysis

## Overview

This project analyzes customer shopping behavior to uncover insights that support data-driven business decisions. The workflow covers the complete data analytics lifecycle — from data loading and cleaning in Python, SQL-based analysis on relational databases, to interactive visualization using Power BI, followed by a business report and presentation.

The goal is to demonstrate practical data analyst skills in **EDA, SQL, dashboarding, and storytelling**, in a recruiter-friendly, end-to-end project.

---

## Dataset

* **Total Records:** ~3,900 purchase transactions
* **Features:** 18 attributes covering demographics, purchases, reviews, subscriptions, and behavior
* **Coverage:** 50 locations, 25 product types across multiple categories
* **Key Fields:** Gender, Age Group, Product, Purchase Amount, Review Rating, Subscription Status, Shipping Type, Discounts

---

## Tools & Technologies

* **Programming:** Python (Pandas, NumPy, Matplotlib)
* **Databases:** PostgreSQL / MySQL / SQL Server
* **SQL:** Joins, Aggregations, CTEs, Window Functions
* **Visualization:** Power BI
* **Reporting:** Business report (PDF)
* **Presentation:** Gamma (PPT-style presentation)
* **Version Control:** Git & GitHub

---

## Project Steps

1. **Data Loading**

   * Imported the dataset into Python using Pandas

2. **Exploratory Data Analysis (EDA)**

   * Reviewed structure, summary statistics, and distributions
   * Identified trends in revenue, ratings, and customer segments

3. **Data Cleaning**

   * Handled missing values and inconsistent formats
   * Standardized column names and data types

4. **SQL Analysis**

   * Loaded cleaned data into relational databases
   * Wrote SQL queries to analyze revenue, customer segments, subscriptions, discounts, and product performance

5. **Dashboard Development**

   * Built an interactive Power BI dashboard with KPIs, filters, and visuals

6. **Insights & Reporting**

   * Documented insights and recommendations in a structured report

7. **Presentation**

   * Created a concise business presentation using Gamma for stakeholder communication

---

## Dashboard Overview

The Power BI dashboard highlights:

* Total customers and total purchases
* Average purchase value and customer ratings
* Revenue by gender, age group, and subscription status
* Customer segmentation (New, Returning, Loyal)
* Top-performing products and categories

Designed for **quick executive-level insights** with interactive slicers.

---

## Key Results & Insights

* Male customers contribute a larger share of total revenue
* Loyal customers form the majority of the customer base, indicating strong retention
* Subscription and non-subscription customers show similar average spend, but non-subscribers drive higher total revenue due to volume
* Accessories and footwear receive the highest customer ratings
* Younger and middle-aged customers generate the highest revenue

---

## Strategic Recommendations

* Strengthen loyalty programs to retain high-value customers
* Improve subscription conversion with exclusive benefits
* Promote top-rated products more aggressively
* Apply targeted marketing to high-revenue age groups
* Review discount strategies to balance growth and margins

---

## How to Run the Project

1. **Clone the Repository**

   ```bash
   git clone <repository-url>
   ```

2. **Python Analysis**

   * Open the Jupyter Notebook
   * Install required libraries

   ```bash
   pip install pandas numpy matplotlib
   ```

   * Run all cells for EDA and data cleaning

3. **SQL Analysis**

   * Import the cleaned dataset into PostgreSQL / MySQL / SQL Server
   * Execute queries from `customer_behavior_analysis.sql`

4. **Power BI Dashboard**

   * Open `customer_behavior_dashboard.pbix` in Power BI Desktop
   * Refresh data connections if needed

5. **Report & Presentation**

   * Review the PDF report for detailed insights
   * Open the Gamma presentation for a summarized business view

---


