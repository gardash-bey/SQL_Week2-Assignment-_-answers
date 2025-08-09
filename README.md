# SQL Assignment Solutions

This repository contains solutions to SQL assignment questions. The queries are written in standard SQL and are compatible with most relational database management systems. Please review the notes below for any DBMS-specific syntax considerations.

## Files
- `answers.sql`: Contains all the SQL queries for the assignment questions.

## Assignment Questions & Solutions

1. **Retrieve checkNumber, paymentDate, and amount from payments table**
   ```sql
   SELECT checkNumber, paymentDate, amount FROM payments;
   ```

2. **Retrieve orderDate, requiredDate, and status of orders that are 'In Process', sorted by orderDate descending**
   ```sql
   SELECT orderDate, requiredDate, status FROM orders WHERE status = 'In Process' ORDER BY orderDate DESC;
   ```

3. **Display firstName, lastName, and email of employees whose job title is 'Sales Rep', ordered by employeeNumber descending**
   ```sql
   SELECT firstName, lastName, email FROM employees WHERE jobTitle = 'Sales Rep' ORDER BY employeeNumber DESC;
   ```

4. **Retrieve all columns and records from offices table**
   ```sql
   SELECT * FROM offices;
   ```

5. **Fetch productName and quantityInStock from products table, sorted by buyPrice ascending, limit to 5 records**
   ```sql
   SELECT productName, quantityInStock FROM products ORDER BY buyPrice ASC FETCH FIRST 5 ROWS ONLY;
   ```
   - Note: If you are using MySQL, replace the last line with `LIMIT 5` instead of `FETCH FIRST 5 ROWS ONLY`.

## Usage
1. Open your SQL client or database management tool.
2. Copy the queries from `answers.sql` and execute them against your database.
3. Ensure your database contains the required tables and data for accurate results.

## License
This project is for educational purposes only.
