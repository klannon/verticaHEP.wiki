#SQL Language Overview

SQL is a declarative language where the user focuses on what they want instead of how to access it. It is helpful to think of your data has a set and what subset you want instead of individual elements.

All data is stored in a table. You can think of the table as a spreadsheet.

| Institution | Kirk | Picard |
| ------------|------|--------|
| Calvin      | 13   | 1337   |
| Notre Dame  | 500  | 700    |
| Wheaton     | 1116 | 42     |

To access data from the table, a select statement is used. A select statement has the following format:  
Select (column names) from (table name) where (condition is true);