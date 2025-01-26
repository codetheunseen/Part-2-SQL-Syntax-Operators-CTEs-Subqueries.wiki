In SQL, **arithmetic operators** and **logical operators** are used to perform mathematical and logical operations, respectively. Here's a breakdown of each:

### 1. **Arithmetic Operators**
These operators are used to perform mathematical operations on numeric data types in SQL.

#### **Common Arithmetic Operators**:
- **`+` (Addition)**: Adds two numbers.
- **`-` (Subtraction)**: Subtracts one number from another.
- **`*` (Multiplication)**: Multiplies two numbers.
- **`/` (Division)**: Divides one number by another.
- **`%` (Modulo)**: Returns the remainder of a division.

#### **Syntax**:
```sql
SELECT column1 + column2 AS result FROM table_name;
SELECT column1 - column2 AS result FROM table_name;
SELECT column1 * column2 AS result FROM table_name;
SELECT column1 / column2 AS result FROM table_name;
SELECT column1 % column2 AS result FROM table_name;
```

#### **Example**:
```sql
SELECT price + tax AS total_price FROM products;
```
This query adds the values in the `price` and `tax` columns to calculate the `total_price`.

### 2. **Logical Operators**
These operators are used to combine multiple conditions in SQL queries, returning a boolean result (TRUE, FALSE, or NULL).

#### **Common Logical Operators**:
- **`AND`**: Returns TRUE if both conditions are true.
- **`OR`**: Returns TRUE if at least one of the conditions is true.
- **`NOT`**: Reverses the result of a condition (TRUE becomes FALSE and vice versa).

#### **Syntax**:
```sql
SELECT * FROM table_name WHERE condition1 AND condition2;
SELECT * FROM table_name WHERE condition1 OR condition2;
SELECT * FROM table_name WHERE NOT condition;
```

#### **Example**:
```sql
SELECT * FROM employees WHERE salary > 50000 AND department = 'HR';
```
This query returns rows where both conditions (`salary > 50000` and `department = 'HR'`) are true.

```sql
SELECT * FROM employees WHERE NOT department = 'Sales';
```
This query returns rows where the department is not "Sales".

### Combining Arithmetic and Logical Operators:
You can combine arithmetic and logical operators within the same query.
```sql
SELECT * FROM orders WHERE (price * quantity) > 1000 AND status = 'Shipped';
```
This query calculates the total price for each order (`price * quantity`) and checks if it is greater than 1000 and if the order's status is "Shipped".