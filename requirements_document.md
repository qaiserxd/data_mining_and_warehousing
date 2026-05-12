# Week 2 Requirement Document

## Scope
- Build a simple Sales data warehouse in MySQL.
- Use mysql.connector from Python.
- Create one fact table and four dimension tables.

## Business Process
- Sales

## Dimensions
- Date
- Customer
- Product
- Store

## Fact Table
- fact_sales(sales_id, date_id, customer_id, product_id, store_id, quantity, amount)

## Content Summary
- Sample dataset type: Sales.
- Star schema structure: 1 fact + 4 dimensions.
- Technology: Python + mysql.connector + MySQL.
