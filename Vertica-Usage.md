#Vertica Usage

##Getting Data into Vertica
First, create a data table.

    Create table [table name] ( [column 1 name] [data type], [column 2 name] [data type],...);

If you are creating a toy example, "copy from stdin" is a fast, easy way to create tables with which to play.

    copy [table name] from stdin;
    [1st column data] | [2nd column data] | ...
    [1st column data] | [2nd column data] | ...
    ...
    \.

To load data from a text file, use copy from file. Scripts used to create tables contain examples. One could be found under verticaHEP/verticaScripts/skimmingPhase/scaleTest

    Copy [table name] from [path to file];

##Connecting with Python
1. Import hp_vertica_client  
2. Form a connection with connection = hp_vertica_client.connect()  
3. Create a cursor by cursor = connection.cursor()  
4. Use cursor.execute("SQL statement") to send queries to Vertica  
5. Use cursor.fetchall() to grab results of query  

##Useful Vertica Commands from vsql
When in vsql:

\i'programName.sql' will run a sql script.   
\dt will list all data tables  
\x will turn on expanded display. It makes results with many columns more readable.  
\q will exist vsql
