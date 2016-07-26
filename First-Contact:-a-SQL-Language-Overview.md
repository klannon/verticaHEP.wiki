#SQL Language Overview

SQL is a declarative language where the user focuses on what they want instead of how to access it. It is helpful to think of your data has a set and what subset you want instead of individual elements.

All data is stored in a table. You can think of the table as a spreadsheet. We will use the following table, KirkOrPicard as an example.

KirkOrPicard

| Institution | Kirk | Picard |
| ------------|------|--------|
| Calvin      | 13   | 1337   |
| Notre Dame  | 500  | 700    |
| Hope        | 1116 | 42     |

To access data from the table, a select statement is used. A simple select statement has the following format:  
Select (column names) from (table name) where (condition is true);  
For example, if you wanted all of the information from the table, you would use: 
 
    Select * from KirkOrPicard;  

In SQL, * says to grab everything. Since no where condition is used all rows are returned. Capitalization does not matter.  

    sELeCt * FROm KirkORPICARD; would return the same thing.  

If you wanted just the information for Notre Dame:  

    Select * from KirkOrPicard where Institution = 'Notre Dame'

If you wanted the institutions where more people picked Picard:
  
    Select Institution from KirkOrPicard where Picard > Kirk;  

If you also wanted to see the proportion of the respondants who picked Picard:

    Select Institution, Picard/(Picard+Kirk) as Proportion from KirkOrPicard where Picard > Kirk;  

The "as Proportion" statement will title the column with the proportion as "Proportion."

Multiple conditions can be used in a where statement. Let's add a few more columns to the table and rename it BestCharacters

BestCharacters

| Institution | Kirk | Picard | Spock | Data |
| ------------|------|--------|-------|------|
| Calvin      | 13   | 1337   | 100   | 42   |
| Notre Dame  | 500  | 1701   | 96    | 200  |
| Hope        | 1116 | 42     | 11    | 13   |

If you wanted the institutions where more people picked Picard over Kirk and Data over Spock: 
 
    Select Institution from BestCharacters where Picard > Kirk and Data > Spock;

This could also be done with a sub-query. You can think of a sub-query as creating a temporary table which is a subset of the original table. An alias has to be given to the sub-query results. An alias is a temporary name by which the results can be accessed. With a sub-query, a select statement has the form:  

    Select (column names) from [Select (column names) from (table name) where (condition is true)] as (sub-query alias) where (condition is true);

To rewrite the previous query with a sub-query: 
 
    Select Institution from (Select * from BestCharacters where Picard > Kirk) as Picard where Data > Spock;

##Aggregations
In SQL, you can group