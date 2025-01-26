# SQL Syntax, Order of execution

## **DESCRIBE**
The `DESCRIBE` function in SQL (or `DESC`) is used to display the structure of a table, including details about its columns, data types, constraints, and other metadata.

**Syntax**:  
```sql
DESCRIBE Table_name;
-- or
DESC Table_name;
```

---

## **SELECT**
Specifies the columns you want to retrieve from a table. It defines what data will be displayed in the result.

**Syntax**:  
```sql
SELECT Column_name1, Column_name2, Column_name3
FROM Table;
```

---

## **WHERE**
Filters rows based on specified conditions. It determines which records are included in the result.

**Syntax**:  
```sql
SELECT Column_name1, Column_name2, Column_name3
FROM Table
WHERE Column_name3 >= 10;
```

---

## **GROUP BY**
Groups rows with the same values in specified columns. It is used with aggregate functions like `SUM` or `COUNT`.

**Syntax**:  
```sql
SELECT Column_name1, Column_name2, Column_name3, SUM(Column_name4) AS Total
FROM Table
WHERE Column_name3 >= 10
GROUP BY Column_name1, Column_name2, Column_name3;
```

---

## **HAVING**
Filters grouped data based on aggregate conditions. It works similarly to `WHERE` but applies to grouped results.

**Syntax**:  
```sql
SELECT Column_name1, Column_name2, Column_name3, SUM(Column_name4) AS Total
FROM Table
WHERE Column_name3 >= 10
GROUP BY Column_name1, Column_name2, Column_name3
HAVING Total > 4;
```

---

## **ORDER BY**
Sorts the results in ascending (default) or descending order based on one or more columns.

**Syntax**:  
```sql
SELECT Column_name1, Column_name2, Column_name3, SUM(Column_name4) AS Total
FROM Table
WHERE Column_name3 >= 10
GROUP BY Column_name1, Column_name2, Column_name3
HAVING Total > 200
ORDER BY Column_name1 DESC;
```

---

## **LIMIT**
Restricts the number of rows returned in the result. Useful for previewing data or testing queries.

**Syntax**:  
```sql
SELECT Column_name1, Column_name2, Column_name3, SUM(Column_name4) AS Total
FROM Table
WHERE Column_name3 >= 10
GROUP BY Column_name1, Column_name2, Column_name3
HAVING Total > 4
ORDER BY Column_name1 DESC
LIMIT 1000;
```