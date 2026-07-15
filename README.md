# Retail Sales Analysis SQL Project

## Project Overview

**Project Title**: Retail Sales Analysis  
**Level**: Beginner  
**Database**: `p1_retail_db`

In order to examine, clean, and analyse retail sales data, this project aims to illustrate SQL skills and methods commonly employed by data analysts. Establishing a retail sales database, conducting exploratory data analysis (EDA), and using SQL queries to address certain business concerns are all part of the project. For anyone who wish to establish a strong foundation in SQL and are just starting out in data analysis, this project is perfect.

## Objectives

1. **Set up a retail sales database**: Create and populate a retail sales database with the provided sales data.
2. **Data Cleaning**: Identify and remove any records with missing or null values.
3. **Exploratory Data Analysis (EDA)**: Perform basic exploratory data analysis to understand the dataset.
4. **Business Analysis**: Use SQL to answer specific business questions and derive insights from the sales data.

## Project Structure

### 1. Database Setup

- **Database Creation**: The project starts by creating a database named `project_1`.
- **Table Creation**: A table named `retail_sales` is created to store the sales data. The table structure includes columns for transaction ID, sale date, sale time, customer ID, gender, age, product category, quantity sold, price per unit, cost of goods sold (COGS), and total sale amount.

```sql
CREATE TABLE retail_sales (
    transactions_id INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id INT,
    gender VARCHAR(15),
    age INT,
    category VARCHAR(15),
    quantity INT,
    price_per_unit FLOAT,
    cogs FLOAT,
    total_sale FLOAT
);

USE  project_1;

```

### 2. Data Exploration & Cleaning

- **Record Count**: Determine the total number of records in the dataset.
- **Customer Count**: Find out how many unique customers are in the dataset.
- **Category Count**: Identify all unique product categories in the dataset.
- **Null Value Check**: Check for any null values in the dataset and delete records with missing data.

SELECT * FROM retail_sales LIMIT 10;
SELECT COUNT(*) FROM retail_sales;

SELECT * FROM retail_sales 
WHERE 
sale_date IS NULL
OR 
 sale_time IS NULL
OR
 customer_id IS NULL
OR
 gender IS NULL
OR
 age IS NULL;
```

### 3. Data Analysis & Findings

The following SQL queries were developed to answer specific business questions:

1. **What is the total sale?**:
```sql
SELECT  COUNT(*) as total_sales FROM retail_sales;
```

2. **How many unique customers are there and how many categories are there? **:
```sql
SELECT COUNT( DISTINCT customer_id) as no_of_cust FROM retail_sales;
SELECT COUNT( DISTINCT category) as num_of_categories FROM retail_sales;
SELECT DISTINCT category FROM retail_sales;
```

3. **SQL Query to retrieve all column for sales made on a specific date
SELECT *
FROM retail_sales 
WHERE sale_date = '2022-11-05';
```

4. **WSQL Query to retrieve all the transactions made under the 'clothing' category and the quanitity sold is more than 10 in the month of november of **:
```sql
SELECT COUNT() 
FROM retail_sales
WHERE category = 'Clothing' ;
```

5. **SQL query to calculate the total sales from each category:
```sql
SELECT 
category,
SUM(total_sale) as net_sale,
COUNT(*) as total_orders
FROM retail_sales
GROUP BY 1;
```

6. **SQL query to find the average number of customers who purchased items from the "Beauty" category**:
```sql
SELECT 
ROUND(AVG(age),2)
FROM retail_sales
WHERE category = 'Beauty' ;

```

7. **SQL Query to find all the transactions where total sale is greater than 1000:
```sql
SELECT *
FROM retail_sales 
WHERE total_sale > 1000 ;

```

8. **SQL Query to find the total number of transactions made by each gender in each category:
```sql
SELECT 
category,
gender,
COUNT(*) 
FROM retail_sales
GROUP 
BY
category, 
gender
ORDER BY 1;
```

9. **SQL Query to calculate the average sales for each month and also the month with the highest sale in each year**:
```sql
SELECT * FROM retail_sales;
SELECT 
YEAR(sale_date) as Year,
MONTH(sale_date) as Month,
AVG(total_sale)
FROM retail_sales
GROUP BY
1,
2
ORDER BY 1,
3 DESC ;
```

10. **SQL Query to find the top 5 customers based on the highest total sales**:
```sql
SELECT 
customer_id,
SUM(total_sale) as total_sales
FROM retail_sales
GROUP BY 1
ORDER BY 2 DESC
LIMIT 5;
```

11. **SQL Query to find the number of unique customers who purchased items from each category**:
```sql
SELECT 
category,
COUNT( DISTINCT customer_id)
FROM retail_sales
GROUP BY 1;
```

## Findings

- **Customer Demographics**: TSales are spread throughout several categories, including clothing and beauty, and the dataset include clients of all ages.
- **High-Value Transactions**: Premium purchases were indicated by a number of transactions with a total sale amount exceeding $1,000.
- **Sales Trends**:Variations in sales are revealed by monthly research, which aids in determining peak seasons.
- **Customer Insights**: The analysis determines which product categories are most popular and which customers spend the most.
## Reports

- **Sales Summary**: A detailed report summarizing total sales, customer demographics, and category performance.
- **Trend Analysis**: Insights into sales trends across different months and shifts.
- **Customer Insights**: Reports on top customers and unique customer counts per category.

## Conclusion

This project covers database setup, data cleansing, exploratory data analysis, and business-driven SQL queries, providing a thorough introduction to SQL for data analysts. By comprehending sales trends, consumer behaviour, and product performance, the project's findings can influence corporate decisions.

AUTHOR- Ridhima Sehgal
Linkedin- [https://www.linkedin.com/in/ridhima-sehgal-b75b3b226/](url)


