# 📊 Task 2 - SQL for Data Extraction

## 📌 Project Overview

This project is the second task of my **Data Analytics Internship at ApexPlanet Software Pvt. Ltd.**

The objective of this task is to develop strong SQL skills for data extraction and analysis by working with a cleaned dataset. The project includes SQL fundamentals, advanced SQL concepts, business query analysis, and Python integration using SQLite.

---

## 🎯 Objectives

- Import cleaned dataset into SQLite database
- Practice SQL fundamentals
- Learn advanced SQL concepts
- Perform business data analysis using SQL
- Connect Python with SQLite
- Execute SQL queries using Pandas
- Generate business insights from the dataset

---

## 🛠️ Tech Stack

- Python
- SQLite
- SQL
- Pandas
- Jupyter Notebook
- Matplotlib
- Git & GitHub

---

## 📂 Project Structure

```
Task-2-SQL-Data-Extraction/
│
├── dataset/
│   └── cleaned.csv
│
├── database/
│   └── sales.db
│
├── notebooks/
│   └── SQL_Python.ipynb
│
├── sql/
│   └── queries.sql
│
├── README.md

```

---

## 📚 SQL Concepts Covered

### SQL Fundamentals

- SELECT
- WHERE
- ORDER BY
- LIMIT
- DISTINCT
- GROUP BY
- HAVING

### Advanced SQL

- Aggregate Functions
- CASE Statements
- Subqueries
- Common Table Expressions (CTEs)
- Views

### Window Functions

- ROW_NUMBER()
- RANK()
- LAG()
- LEAD()

---

## 📈 Business Questions Solved

- Top 5 products by sales
- Monthly sales trend
- Category-wise sales analysis
- Region-wise sales performance
- Customer spending analysis
- Top-performing cities
- Average sales
- Highest profit-generating products
- Order distribution by category
- Highest Sub-category sales

---

## 🐍 Python + SQL Integration

The project integrates SQLite with Python using the following libraries:

- sqlite3
- pandas.read_sql()
- matplotlib

Python is used to:

- Connect to SQLite database
- Execute SQL queries
- Load query results into DataFrames
- Visualize business insights

---

## 📊 Sample SQL Query

```sql
SELECT Category,
       SUM(Sales) AS TotalSales
FROM sales
GROUP BY Category
ORDER BY TotalSales DESC;
```

---

## 📌 Key Learning Outcomes

- Developed practical SQL querying skills.
- Learned advanced SQL techniques including CTEs and window functions.
- Built reusable SQL scripts.
- Connected Python with SQLite for automated data extraction.
- Answered real-world business questions using SQL.
- Improved data analysis and reporting skills.

---

## 🚀 Deliverables

- SQL Query File (.sql)
- SQLite Database
- Jupyter Notebook
- Business Insights
- GitHub Repository
- Documentation

---

## 👩‍💻 Author

**Ishita Mondal**

Aspiring Data Analyst | Python | SQL | Power BI | Excel | Data Visualization

### Connect with me

- LinkedIn: https://www.linkedin.com/in/your-linkedin-profile
- GitHub: https://github.com/your-github-username

---

## ⭐ Acknowledgement

This project was completed as part of the **Data Analytics Internship Program** at **ApexPlanet Software Pvt. Ltd.**
