#Tips for writing queries and debugging

##Tips

###Break apart queries with views
Views store the query as a strong and executes it at some later time. (I think). Instead of writing long, complicated queries, it is usually easier to break the query into multiple queries. This makes reading the logic more clear and debugging is easier. I don't know if this comes with any performance trade-offs.

###Use aliases when doing joins
When doing joins, it is helpful to use a short alias for table names. For example, if you are joining preselected_electrons and preselected_muons on run, lumi, event, and sampleID, you would typically write:

    preselected_electrons join preselected_muons on preselected_electrons.run = preselected_muons.run and 
    preselected_electrons.lumi = preselected_muons.lumi and preselected_electrons.event = preselected_muons.event
    and preselected_electrons.sampleID = preselected_muons.sampleID;

Furthermore, you will have to use preselected_(object).(columnName) for all selections and predicates because joining tables with the same column names requires that you specify from which table a column comes. It is easier to do something like:

    preselected_electrons as t1 join preselected_muons as t2 on t1.run = t2.run and t1.lumi = t2.lumi and t1.event = t2.event 
    and t1.sampleID = t2.sampleID;

This reduces typing and the chance of making a typo which may be hard to find.

##Debugging

###Syntax Error  
A syntax error shows up when you forgot to use a keyword or misspell one. It can also show up from a mismatched parentheses (I think). In a SQL script, using newlines to format the code can help readability and make finding errors easier. As far as I know, you can't include new lines when using Python to connect to Vertica. The first example below shows writing everything on one line. The second example shows how breaking the query into multiple lines improves readability

    Select * from (Select * from table where x = 1 and y = 2 and z = 3) t2 where k > 42 group by col1, col2 having sum(j > 10);

    Select * from
    (Select * from table where x = 1 and y = 2 and z = 3) t2
    where k > 42
    group by col1, col2
    having sum(j > 10);