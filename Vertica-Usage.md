#Vertica Usage

##Getting Data into Vertica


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
