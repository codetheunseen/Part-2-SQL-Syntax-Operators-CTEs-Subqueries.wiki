## **CTEs & SUBQUERIES**

### **CTE (Common Table Expression)**  
A CTE is a temporary result set that you can reference within a `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement. It is defined using the `WITH` keyword.

**Syntax**:  
```sql
WITH Sales_CTE AS (
    SELECT salesperson_id, SUM(sale_amount) AS total_sales
    FROM sales
    GROUP BY salesperson_id
)
SELECT salesperson_id
FROM Sales_CTE
WHERE total_sales > 10000;
```

### **SUBQUERIES**  
A subquery (also known as a nested query) is a query embedded inside another query, typically in the `WHERE`, `FROM`, or `SELECT` clause. It is used to retrieve data for the outer query.

**Syntax**:  
```sql
SELECT employee_id, employee_name
FROM employees
WHERE department_id = (
    SELECT department_id
    FROM departments
    WHERE department_name = 'Sales'
);
```