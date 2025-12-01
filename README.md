# BFH Java Qualifier - SQL Submission

This project is my solution for the **Bajaj Finserv Health Java Qualifier**.

## How it works

- On startup, the app calls the `generateWebhook/JAVA` API to get a `webhook` and `accessToken`.
- It then submits the **assigned SQL query** to the webhook using the token in the `Authorization` header.
- Prints the response in the console.

## Final SQL Query

```sql
WITH emp_totals AS (
    SELECT
        e.EMP_ID,
        e.DEPARTMENT,
        SUM(p.AMOUNT) AS total_salary
    FROM PAYMENTS p
    JOIN EMPLOYEE e ON e.EMP_ID = p.EMP_ID
    WHERE DAY(p.PAYMENT_TIME) <> 1
    GROUP BY e.EMP_ID, e.DEPARTMENT
),
dept_max AS (
    SELECT
        DEPARTMENT,
        MAX(total_salary) AS max_salary
    FROM emp_totals
    GROUP BY DEPARTMENT
)
SELECT
    d.DEPARTMENT_NAME,
    dm.max_salary AS SALARY,
    CONCAT(e.FIRST_NAME, ' ', e.LAST_NAME) AS EMPLOYEE_NAME,
    TIMESTAMPDIFF(YEAR, e.DOB, CURDATE()) AS AGE
FROM dept_max dm
JOIN emp_totals et
  ON et.DEPARTMENT = dm.DEPARTMENT
  AND et.total_salary = dm.max_salary
JOIN EMPLOYEE e
  ON e.EMP_ID = et.EMP_ID
JOIN DEPARTMENT d
  ON d.DEPARTMENT_ID = dm.DEPARTMENT
ORDER BY d.DEPARTMENT_NAME;
```

## 📸 Sample Output

Here is the actual console output after running the app:

![Output Screenshot](Output.jpeg)
