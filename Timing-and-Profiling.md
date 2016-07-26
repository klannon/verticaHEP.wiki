#Timing and Profiling

##ROOT in C++
When trying to understand how ROOT spends its time in C++, it is best to use a binary instead of a macro.

(double check this) Variables.h was a function called getWallTime. Calling it before and after a section of code and subtracting the times will tell you how long that section took.

strace -c -f will tell you what system calls where made. The -f option tells strace to keep track of any child threads that may be spawned. Usage: strace -c -f ./rootProgram

/usr/bin/time -v tells you about user time and system time. It will also spit out a bunch of other information that I'm not sure what to do with. Usage: /usr/bin/time -v ./rootProgram

(double check this) perf record tells you about what functions are taking the most time. Usage: perf record ./rootProgram Type perf report in the terminal to get the results of perf record. There is a visualization that is supposed to be very good that can be used with perf. I haven't looked into to it. Google Flame Graph or perf Flame Graph to get more information.

##Vertica
###Timing
When running a SQL script within vsql, typing \timing turns on the timing option. It will tell you how long each statement took.

If using a python script to communicate with Vertica, you can import time and call time.time() to get the current time. Calling time.time(), saving that value to a variable, startTime for instance, and calling time.time() - startTime after a section you want to time will give you how long the section took.

###Explain Plan
Writing explain before a query will generate an explain plan which tells how Vertica plans to execute the query. To use the allplans script written by Jason, type: vsql -c 'explain (query)' | allplans. A .ps and .pdf file will be generated in the /tmp directory. For me, the easiest way to view the pdf was to download it onto my personal machine. Example courtesy of Jason:

[newdbadmin@vertica ~]$ vsql -c 'explain select * from vs_nodes' | allplans  
[newdbadmin@vertica ~]$ ls -lrth /tmp/  
total 40K  
-rw-r--r-- 1 newdbadmin verticadba  14K Jul  7 09:02 plan92172.ps  
-rw-r--r-- 1 newdbadmin verticadba 4.0K Jul  7 09:02 plan92172.pdf  
-rw-r--r-- 1 newdbadmin verticadba  14K Jul  7 09:07 plan93212.ps  
-rw-r--r-- 1 newdbadmin verticadba 4.0K Jul  7 09:07 plan93212.pdf  

###Execution engine profiling
To look at the execution engine profiling, write profile before a query. A hint will be written from Vertica which contains a transaction_id. Using the transaction_id, you can find what operators where called and how much time was spent on each. Example below:

PROFILE SELECT * FROM preselected_muons_small WHERE validFrac >= 0.8 and lepMVA > 0.75 and segCompatibility > CASE WHEN isGlobalMuon = 1 and normalizedChi2 < 3 and localChi2 < 12 and trKink < 20 THEN 0.303 ELSE 0.451 END ;  
NOTICE 4788:  Statement is being profiled  
HINT:  Select * from v_monitor.execution_engine_profiles where **transaction_id=45035996273911867** and statement_id=4;  NOTICE 3557:  Initiator memory for query: [on pool general: 57067 KB, minimum: 57067 KB]

newdbadmin=> select count(*) from dc_execution_engine_profiles where **transaction_id = 45035996273911867**;  
 count

   851
(1 row)

select operator_name, counter_name, counter_tag, counter_value from dc_execution_engine_profiles where **transaction_id = 45035996273911867** and counter_name ilike '%execution time%';

