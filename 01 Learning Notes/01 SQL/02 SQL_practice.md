#  MySQL Self Practice: 18 Intermediate to Advanced Questions

Padhne ke baad asli test practice hai. Ye MySQL 8.0+ ke liye hain.

**Tables:**
`employees(id, name, email, dept, salary, manager_id, hire_date)`
`customers(id, name)` · `orders(id, customer_id, amount, order_date)`

## 1. Numeric, String & Date Functions

**Q1. Email ka domain nikalo.**
```sql
SELECT SUBSTRING_INDEX(email, '@', -1) AS domain FROM employees;
```
**Q2. Har employee ke completed years nikalo.**
```sql
SELECT name, TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) AS years
FROM employees;
```

## 2. Window Functions

**Q3. Department average se salary ka difference.**
```sql
SELECT name, salary - AVG(salary) OVER (PARTITION BY dept) AS diff
FROM employees;
```
**Q4. Har customer ke pichhle order se amount ka change.**
```sql
SELECT customer_id, order_date,
  amount - LAG(amount) OVER
    (PARTITION BY customer_id ORDER BY order_date, id) AS change_amt
FROM orders;
```

## 3. Ranking Functions

**Q5. Har department ke top 2 salary levels.**
```sql
SELECT * FROM (
  SELECT name, dept, salary, DENSE_RANK() OVER
    (PARTITION BY dept ORDER BY salary DESC) AS rnk
  FROM employees) t
WHERE rnk <= 2;
```
**Q6. Har customer ka latest order.**
```sql
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER
    (PARTITION BY customer_id ORDER BY order_date DESC, id DESC) AS rn
  FROM orders) t
WHERE rn = 1;
```

## 4. Subqueries

**Q7. Apne department average se zyada kamane wale.**
```sql
SELECT e.name FROM employees e
WHERE e.salary > (SELECT AVG(salary) FROM employees
                  WHERE dept = e.dept);
```
**Q8. Jin customers ne kabhi order nahi kiya.**
```sql
SELECT c.name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o
                  WHERE o.customer_id = c.id);
```

## 5. CTEs

**Q9. Average se zyada total spend wale customers.**
```sql
WITH t AS (
  SELECT customer_id, SUM(amount) AS total
  FROM orders GROUP BY customer_id
)
SELECT * FROM t WHERE total > (SELECT AVG(total) FROM t);
```
**Q10. Employee hierarchy level ke saath.**
```sql
WITH RECURSIVE h AS (
  SELECT id, name, 1 AS lvl FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.name, h.lvl + 1
  FROM employees e JOIN h ON e.manager_id = h.id
)
SELECT * FROM h;
```

## 6. Real-Time Scenarios

**Q11. Month-over-month revenue growth %.**
```sql
WITH m AS (
  SELECT DATE_FORMAT(order_date, '%Y-%m') AS mon, SUM(amount) AS rev
  FROM orders GROUP BY mon
)
SELECT mon, ROUND((rev - LAG(rev) OVER (ORDER BY mon)) * 100
  / NULLIF(LAG(rev) OVER (ORDER BY mon), 0), 2) AS growth_pct
FROM m;
```
Note: ye pichhle available month se compare karta hai.

**Q12. Duplicate emails delete karo, sabse chhota `id` rakho.**
```sql
DELETE e1 FROM employees e1
JOIN employees e2 ON e1.email = e2.email AND e1.id > e2.id;
```
⚠️ Pehle `SELECT` se check karo aur backup lo.

## 7. Views

**Q13. Department summary view banao.**
```sql
CREATE VIEW dept_summary AS
SELECT dept, COUNT(*) AS headcount, AVG(salary) AS avg_salary
FROM employees GROUP BY dept;
```
**Q14. View se IT ke bahar insert/update rokna ho to?**
```sql
CREATE VIEW it_staff AS
SELECT * FROM employees WHERE dept = 'IT'
WITH CHECK OPTION;
```

## 8. Stored Procedures

**Q15. Department ka headcount `OUT` parameter mein do.**
```sql
DELIMITER $$
CREATE PROCEDURE dept_count(IN p_dept VARCHAR(50), OUT p_total INT)
BEGIN
  SELECT COUNT(*) INTO p_total FROM employees WHERE dept = p_dept;
END $$
DELIMITER ;

CALL dept_count('IT', @total);
SELECT @total;
```
**Q16. Negative percentage rok kar salary hike do.**
```sql
DELIMITER $$
CREATE PROCEDURE hike(IN p_id INT, IN p_pct DECIMAL(5,2))
BEGIN
  IF p_pct < 0 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Invalid percentage';
  END IF;
  UPDATE employees SET salary = salary * (1 + p_pct / 100)
  WHERE id = p_id;
END $$
DELIMITER ;
```

## 9. User Defined Functions

**Q17. Salary band return karo.**
```sql
CREATE FUNCTION salary_band(s DECIMAL(10,2))
RETURNS VARCHAR(10) DETERMINISTIC
RETURN CASE WHEN s >= 100000 THEN 'High'
            WHEN s >= 50000 THEN 'Mid'
            ELSE 'Low' END;
```
**Q18. Customer ka total spend return karo.**
```sql
CREATE FUNCTION total_spend(p_id INT)
RETURNS DECIMAL(12,2) READS SQL DATA
RETURN (SELECT COALESCE(SUM(amount), 0)
        FROM orders WHERE customer_id = p_id);
```

---
**Skills:** MySQL · SQL Query Writing · Window Functions · CTEs · Stored Procedures · Data Analysis

#SQL #MySQL #InterviewPrep #LearningInPublic