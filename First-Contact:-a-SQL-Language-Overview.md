#SQL Language Overview

Code which goes along with all of the examples can be found under verticaHEP/tutorials/SQL_intro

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
In SQL, you can group rows together to answer questions about a category. The 'group by' clause is added to the query to group rows. The query has the form:

    Select (column names) from (table name) where (condition is true) group by (column names) having (condition);

Let's alter BestCharacters to break down the information by departments.

BestCharacters

| Institution | Department | Kirk | Picard | Spock | Data |
| ------------|------------|------|--------|-------|------|
| Calvin      | Physics    | 1    | 500    | 42    | 3    |
| Calvin      | Math       | 2    | 800    | 50    | 2    |
| Calvin      | CS         | 10   | 37     | 8     | 37   |
| Notre Dame  | Physics    | 200  | 500    | 30    | 15   |
| Notre Dame  | Math       | 250  | 500    | 60    | 15   |
| Notre Dame  | CS         | 50   | 701    | 6     | 170  |
| Hope        | Physics    | 600  | 42     | 0     | 2    |
| Hope        | Math       | 300  | 0      | 8     | 5    |
| Hope        | CS         | 216  | 0      | 3     | 6    |

Let's find how many people at each institution picked each character.

    Select Institution, SUM(Kirk) as Kirk, SUM(Picard) as Picard, SUM(Spock) as Spock, SUM(Data) as Data from BestCharacters group by Institution;

When grouping by a column, any information you want to see from another column must use an aggregate function or be used in the group by. In the above example, SUM() is an example of an aggregate function.

Let's also find out if the different departments tend to pick a certain character.

    Select Department, SUM(Kirk) as Kirk, SUM(Picard) as Picard, SUM(Spock) as Spock, SUM(Data) as Data from BestCharacters group by Department;

If we wanted to only see institutions where more people picked Picard over Kirk:

    Select Institution from BestCharacters group by Institution having SUM(Picard) > SUM(Kirk);

The 'having' clause acts as a 'where' clause for aggregations.


##Joins
Joins provide a method for connecting tables which share at least one common column. An inner join matches rows from one table to rows from another table on matching values in one or more columns. If no match is found for a given row, that row is not included in the join.

Let's create another table. The Calvin CS department and Hope are not present in this one.

StarWars_StarTrek

| Institution | Department | StarWars | StarTrek | 
| ------------|------------|----------|----------|
| Calvin      | Physics    | 6        | 3        | 
| Calvin      | Math       | 8        | 10       | 
| Notre Dame  | Physics    | 15       | 17       | 
| Notre Dame  | Math       | 30       | 11       |
| Notre Dame  | CS         | 33       | 28       | 

If we inner joined BestCharacters with StarWars_StarTrek on Institution and Department. 
 
    Select * from BestCharacters inner join StarWars_StarTrek on BestCharacters.Institution = StarWars_StarTrek.Institution and BestCharacters.Department = StarWars_StarTrek.Department;

The resulting table would look something like this:

| Institution | Department | Kirk | Picard | Spock | Data | Institution | Department | StarWars | StarTrek | 
| ------------|------------|------|--------|-------|------|-------------|------------|----------|----------|
| Calvin      | Physics    | 1    | 500    | 42    | 3    | Calvin      | Physics    | 6        | 3        | 
| Calvin      | Math       | 2    | 800    | 50    | 2    | Calvin      | Math       | 8        | 10       | 
| Notre Dame  | Physics    | 200  | 500    | 30    | 15   | Notre Dame  | Physics    | 15       | 17       |
| Notre Dame  | Math       | 250  | 500    | 60    | 15   | Notre Dame  | Math       | 30       | 11       |
| Notre Dame  | CS         | 50   | 701    | 6     | 170  | Notre Dame  | CS         | 33       | 28       |

All rows corresponding to Calvin CS and Hope are not included.

A left outer join preserves all rows from the table on the left side of the join statement. If no matching row is found, the information from the table on the left is kept but nulls (I think it is a null) are put in place for columns from the other table. If we looked at BestCharacters left outer joined StarWars_StarTrek, 

    Select * from BestCharacters left outer join StarWars_StarTrek on BestCharacters.Institution = StarWars_StarTrek.Institution and BestCharacters.Department = StarWars_StarTrek.Department;

we would see something like:

| Institution | Department | Kirk | Picard | Spock | Data | Institution | Department | StarWars | StarTrek | 
| ------------|------------|------|--------|-------|------| ------------|------------|----------|----------|
| Calvin      | Physics    | 1    | 500    | 42    | 3    | Calvin      | Physics    | 6        | 3        | 
| Calvin      | Math       | 2    | 800    | 50    | 2    | Calvin      | Math       | 8        | 10       | 
| Calvin      | CS         | 10   | 37     | 8     | 37   | NULL        | NULL       | NULL     | NULL     |
| Notre Dame  | Physics    | 200  | 500    | 30    | 15   | Notre Dame  | Physics    | 15       | 17       |
| Notre Dame  | Math       | 250  | 500    | 60    | 15   | Notre Dame  | Math       | 30       | 11       |
| Notre Dame  | CS         | 50   | 701    | 6     | 170  | Notre Dame  | CS         |33        | 28       |
| Hope        | Physics    | 600  | 42     | 0     | 2    | NULL        | NULL       | NULL     | NULL     |
| Hope        | Math       | 300  | 0      | 8     | 5    | NULL        | NULL       | NULL     | NULL     |
| Hope        | CS         | 216  | 0      | 3     | 6    | NULL        | NULL       | NULL     | NULL     |
