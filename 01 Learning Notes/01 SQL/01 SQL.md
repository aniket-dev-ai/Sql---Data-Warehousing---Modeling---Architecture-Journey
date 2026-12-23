#  My MySQL Learning Notes 

Maine SQL ke advanced concepts revise kiye. Jo samjha, wo simple words mein.

## 1. Numeric, String & Date Functions
Data clean aur format karne ke tools.
- **Numeric:** `ROUND`, `CEIL`, `FLOOR`, `MOD`, `ABS`, `TRUNCATE`
- **String:** `CONCAT`, `SUBSTRING`, `TRIM`, `REPLACE`, `UPPER`, `LOWER`, `CHAR_LENGTH` (`LENGTH` bytes ginta hai)
- **Date:** `NOW`, `CURDATE`, `DATEDIFF`, `DATE_ADD`, `DATE_FORMAT`, `TIMESTAMPDIFF`

## 2. Window Functions  
`GROUP BY` rows ko collapse karta hai, window function har row ko bachaakar calculation karta hai.

```sql
SELECT name, dept, salary,
  AVG(salary) OVER (PARTITION BY dept) AS dept_avg,
  SUM(salary) OVER (ORDER BY hire_date, id) AS running_total
FROM employees;
```
Aur bhi: `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, `NTILE`.
💡 `LAST_VALUE` mein frame dhyan se do, warna aksar current row tak ki value milti hai.

## 3. Ranking Functions
Salaries `90, 80, 80, 70` par:

| Function | Result | Samajh |
|---|---|---|
| `ROW_NUMBER` | 1,2,3,4 | Har row unique |
| `RANK` | 1,2,2,4 | Tie ke baad gap |
| `DENSE_RANK` | 1,2,2,3 | No gap |

## 4. Subqueries
Query ke andar query.
- **Types:** scalar (ek value), multi-row (`IN`, `ANY`, `ALL`), derived table (`FROM` mein)
- **Correlated:** outer row par depend karti hai, bade data par slow ho sakti hai
- ⚠️ `NOT IN` ki list mein `NULL` ho to result empty aata hai. `NOT EXISTS` safer hai.

## 5. CTEs
`WITH` se banaya temporary named result. Query readable ho jaati hai. `WITH RECURSIVE` hierarchy (employee → manager) ke liye.

## 6. Real-Time Scenarios
**Top 3 salaries per department:**
```sql
WITH r AS (
  SELECT *, DENSE_RANK() OVER
    (PARTITION BY dept ORDER BY salary DESC) AS rnk
  FROM employees
)
SELECT * FROM r WHERE rnk <= 3;
```
- **2nd highest salary:** upar wali query mein `PARTITION BY` hatao, `rnk = 2`
- **Duplicates:** `GROUP BY email HAVING COUNT(*) > 1`
- **Bina order wale customers:** `LEFT JOIN` + `WHERE o.id IS NULL`
- **Month-over-month growth:** monthly total + `LAG`

## 7. Views
Saved query, virtual table jaisi. Complexity chhupati hai aur sensitive columns secure rakhne mein help karti hai.
```sql
CREATE VIEW emp_public AS
SELECT id, name, dept FROM employees;
```
View data store nahi karta. Har view updatable nahi hota (jaise `GROUP BY` ya `DISTINCT` wala).

## 8. Stored Procedures
Database mein saved SQL logic, `CALL` se chalta hai. `IN`, `OUT`, `INOUT` parameters support karta hai.
```sql
DELIMITER $$
CREATE PROCEDURE get_by_dept(IN p_dept VARCHAR(50))
BEGIN
  SELECT * FROM employees WHERE dept = p_dept;
END $$
DELIMITER ;

CALL get_by_dept('IT');
```

## 9. User Defined Functions
Apna function, jo ek value return karta hai aur `SELECT` mein use hota hai.
```sql
CREATE FUNCTION annual_salary(m DECIMAL(10,2))
RETURNS DECIMAL(12,2) DETERMINISTIC
RETURN m * 12;
```
**Procedure vs Function:** procedure `CALL` hota hai aur multiple results de sakta hai; function query ke andar chalta hai aur ek value deta hai.

## ✅ Key Takeaway
Window functions se analysis, CTEs se readability, aur Views/Procedures se reusability. 