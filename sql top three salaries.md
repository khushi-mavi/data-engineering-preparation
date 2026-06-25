# Top Three salaries
## Problem
Find the top 3 highest salaries in each department.
## Concepts Learned
### DENSE_RANK()
Assigns ranks without gaps when there are ties.
example: 
salary: 100, 90, 90, 80
Ranks:
1,2,2,3
### PARTITION BY
Divides data into groups before applying window function.
Example:
PARTITION BY department_id
Ranks employees separately within 
each department.
## Key Learning 
-window Functions 
-DENSE_RANK()
-PARTITION BY
-CTEs (Common Table Expressions)
## Status
Reviewd and understood the solution.
Need more practice with window functions.
