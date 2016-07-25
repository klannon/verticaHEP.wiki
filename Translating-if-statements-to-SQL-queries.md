# Translating if statements to SQL queries


If you want all jets with Pt greater than 42:  
if statement: if Pt > 42  
SQL query: Select * from jets where Pt > 42;  


If you want the number of jets in an event to be greater than 2:  
if statement: if jet.Size() > 2  
SQL query: Select run, lumi, event, sampleID from jets group by run, lumi, event, sampleID having count(run) > 2;

If you want to find events with two leptons with the same charge:  
if statement:  
(Need to verify that this works) SQL query: Select leptons.run, leptons.lumi, leptons.event, leptons.sampleID from leptons join (select run, lumi, event, sampleID from leptons group by run, lumi, event, sampleID having count(run) = 2) as t2 ON leptons.run = t2.run and leptons.lumi = t2.lumi and leptons.event = t2.event and leptons.sampleID = t2.sampleID group by leptons.run, leptons.lumi, leptons.event, leptons.sampleID having sum(leptons.charge != 0);  
Explanation of the query: The big idea is that comparing individual elements within a subgroup is hard, so we want to find another measure which will say the same thing. Since the charge is +/-1, the sum of the charges in an event will tell us if they are the same. For events with two leptons, a sum charge of 0 says that the charges are different. The query uses a sub-query and a join to limit the events to those with two leptons.
Tip: if the selection is a string of "if statements" where a previous condition was two leptons, checking only the sum and joining with the previous condition is equivalent. Finding two lepton events again in the query would be redundant. 

