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

##Example translations from object and event selection
###Object selection

**Muon Selection**   
English: Chose muons where validFrac is greater than or equal to 0.8 and lepMVA is greater than 0.75 and segCompatibility is greater than 0.303 if isGlobalMuon is true and normalizedChi2 is less than 3 and localChi2 is less than 12 and trKink is less than 20 otherwise choose where segCompatibility is greater than 0.451.  
C++:   

     if (muon.validFrac >= 0.8 && muon.lepMVA > 0.75) {  
        if (muon.isGlobalMuon && muon.normalizedChi2 < 3 && muon.localChi2 < 12 && muon.trKink < 20) {  
           segCom = 0.303;  
        } else { segCom = 0.451;}  
        if (muon.segCompatibility > segCom)  

SQL:

    SELECT * FROM preselected_muons_scale WHERE validFrac >= 0.8 and lepMVA > 0.75 and segCompatibility > CASE WHEN
    isGlobalMuon = 1 and normalizedChi2 < 3 and localChi2 < 12 and trKink < 20 THEN 0.303 ELSE 0.451 END;  

**Electron Selection**  
English: Choose electrons where lepMVA is greater than 0.75 and numMissingInnerHits is 0 and passConversioVeto is true.   
C++:

    if (elec.lepMVA > 0.75 && elec.numMissingInnerHits == 0 && elec.passConversioVeto)

SQL:

    SELECT * FROM preselected_electrons_scale WHERE lepMVA > 0.75 AND numMissingInnerHits = 0 AND passConversioVeto = 1;

###PassCommon
**1st if**  
English: Choose events with more than 3 preselected leptons or more than 1 tight lepton.  
C++:

    if (!( psLeps.size() >3 || tightLeps.size()>1)) return false;

SQL:

    CREATE view comSize_scale1 AS SELECT Run, Lumi, Event, SampleID FROM psLeps_scale GROUP BY Run, Lumi, Event, SampleID having count(Lumi) >3;
    CREATE view comSize_scale2 AS SELECT Run, Lumi, Event, SampleID FROM tightLeps_scale GROUP BY Run, Lumi, Event, SampleID having count(Lumi) >1;
    (SELECT * FROM comSize_scale1) UNION ALL (SELECT * FROM comSize_scale2);
    
**2nd if**  
English: Select events where the max lepton Pt is greater than 20 and the second highest lepton Pt is greater than 10.  
C++:

    if (!(psLeps[0].obj.Pt()>20 && psLeps[1].obj.Pt()>10)) return false;

SQL:

    Select Run, Lumi, Event, SampleID from psLeps_scale group by Run, Lumi, Event, SampleID having max(Pt) > 20 and count( Pt >10 ) >=2;

Explanation: 