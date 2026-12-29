# Data Transformer — SQL Project

A MySQL project demonstrating relational schema design, foreign key constraints, joins, subqueries, date and string functions, window functions, and conditional logic using a `data_transformer` database.

## Overview

The script sets up three tables (`Customers`, `Orders`, and `Employees`), populates sample records, and runs analytical queries covering:

- **Joins:** `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, and full outer join emulation via `UNION`
- **Subqueries:** Filtering customers and employees above average order/salary thresholds
- **Date Functions:** `YEAR()`, `MONTH()`, `DATEDIFF()`, and `DATE_FORMAT()`
- **String Functions:** `CONCAT()`, `REPLACE()`, `UPPER()`, `LOWER()`, and `TRIM()`
- **Window Functions:** Cumulative running totals (`SUM() OVER`) and ranking (`RANK() OVER`)
- **Conditional Logic:** Discount tiers and salary brackets using `CASE`

## Database Schema

| Table | Primary Key | Foreign Keys | Key Columns |
| :--- | :--- | :--- | :--- |
| `Customers` | `CustomerID` | — | `FirstName`, `LastName`, `Email`, `RegistrationDate` |
| `Orders` | `OrderID` | `CustomerID` -> `Customers(CustomerID)` | `OrderDate`, `TotalAmount` |
| `Employees` | `EmployeeID` | — | `FirstName`, `LastName`, `Department`, `HireDate`, `Salary` |

## Project Structure

```text
.
├── README.md
└── data_transformer.sql


Video Link -- https://drive.google.com/file/d/1NiVvU2Ox1wzVBHp39A0RMbQogNKF2en-/view?usp=sharing
