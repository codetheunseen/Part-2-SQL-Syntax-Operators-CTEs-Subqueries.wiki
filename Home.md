•**Describe:** The DESCRIBE function in SQL (or DESC) is used to display the structure of a table, including details about its columns, data types, constraints, and other metadata.

_Syntax: `Describe Table_name or Desc Table_name`_

***

•**SELECT:** Specifies the columns you want to retrieve from a table. It defines what data will be displayed in the result.

_Syntax: `Select Column_name1, Column_name2, Column_name3`_

•**FROM:** Identifies the table(s) you’re pulling data from. It’s the starting point for your query.

_Syntax: `Select Column_name1, Column_name2, Column_name3 From Table`_

•**WHERE:** Filters rows based on specified conditions. It determines which records are included in the result.

_Syntax: 
`Select Column_name1, Column_name2, Column_name3
From Table 1
Where Column_name3 >= 10`_

•**GROUP BY:** Groups rows with the same values in specified columns. Used with aggregate functions (e.g., SUM, COUNT). 

_Syntax: `Select Column_name1, Column_name2, Column_name3, SUM(Column_name4) as Column_name4 From Table Where Column_name3 >= 10 Group BY Column_name1, Column_name2, Column_name3`_

•**HAVING:** Filters grouped data based on aggregate conditions. Similar to WHERE but works on grouped results. 
_Syntax:_
_Select Column_name1, Column_name2, Column_name3, SUM(Column_name4) as Column_name4_
_From Table 1_
_Where Column_name3 >= 10_
_Group by Column_name1, Column_name2, Column_name3_
_Having Column_name4 > 4_

•**ORDER BY:** Sorts the results in ascending (default) or descending order based on one or more columns.
_Syntax: Select Column_name1, Column_name2, Column_name3, SUM(Column_name4)_
_From Table 1_
_Where Column_name3 >= 10_
_Group by Column_name1, Column_name2, Column_name3_
_Having SUM(Column_name4) > 200_
_Order by Column_name1 desc_

•**LIMIT:** Restricts the number of rows returned in the result. Useful for previewing data or testing queries.
_Syntax: Select Column_name1, Column_name2, Column_name3, SUM(Column_name4)_
_From Table 1_
_Where Column_name3 >= 10_
_Group by Column_name1, Column_name2, Column_name3_
_Having Column_name4 > 4_
_Order by Column_name1 desc_
_Limit 1000_

***
**CTEs & SUBQUERIES**

**CTE:**A CTE is a temporary result set that you can reference within a SELECT, INSERT, UPDATE, or DELETE statement. It is defined using the WITH keyword and can be thought of as a named temporary table that exists only during the execution of the query.

_Syntax: _
_WITH Sales_CTE AS (_
    _SELECT salesperson_id, SUM(sale_amount) AS total_sales_
    _FROM sales_
    _GROUP BY salesperson_id)_
_SELECT salesperson_id_
_FROM Sales_CTE_
_WHERE total_sales > 10000;_

**SUBQUERIES:** A subquery (also known as a nested query) is a query embedded inside another query, typically in the WHERE, FROM, or SELECT clause. It’s used to retrieve data that will be used by the outer query.

_Syntax:_
_SELECT employee_id, employee_name_
_FROM employees_
_WHERE department_id = (_
    _SELECT department_id_
    _FROM departments_
    _WHERE department_name = 'Sales');_
***
