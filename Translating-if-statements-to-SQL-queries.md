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

    Select Run, Lumi, Event, SampleID from psLeps_scale where Pt > 10 group by Run, Lumi, Event, SampleID having max(Pt) > 20 and count( Run ) >=2;

Explanation: To get events with the second highest Pt > 10, I found events which had 2 or more leptons with Pt > 10. The max Pt already has to be greater than 10, so events with two Pts greater than 10 says that the second highest Pt must be greater than 10.

**3rd if**  
English: Choose events with more than 1 preselected jets.  
C++:

    if (!((psJets).size()>1)) return false;

SQL:

    SELECT Run, Lumi, Event, SampleID FROM  preselected_jets_scale GROUP BY Run, Lumi, Event, SampleID HAVING COUNT(run) > 1;

**4th if**  
English: Choose events with more than 1 preselected jets which have csv greater than 0.423 or events with more than 0 preselected jets which have csv greater than 0.814.  
C++: Note: taggedjetsloose have csv > 0.423. taggedjetstight have csv > 0.814  

    auto taggedjetstight = keepTagged(psJets,"M");
    auto taggedjetsloose = keepTagged(psJets,"L");
    if (!( (taggedjetsloose.size()>1) || (taggedjetstight.size()>0) )) return false;

SQL:

    CREATE VIEW tagJetsLoose_scale AS SELECT Run, Lumi, Event, SampleID from preselected_jets_scale where csv > 0.423 GROUP BY Run, Lumi, Event, SampleID HAVING COUNT(Run) > 1;
    CREATE VIEW tagJetsTight_scale AS SELECT Run, Lumi, Event, SampleID from preselected_jets_scale where csv > 0.814 GROUP BY Run, Lumi, Event, SampleID HAVING COUNT(Run) > 0;
    (SELECT * FROM tagJetsLoose_scale) UNION ALL (SELECT * FROM tagJetsTight_scale);

###Pass2lss
**1st if**  
English: Choose events with 2 preselected leptons and 2 tight leptons or choose events with 3 preselected leptons and 2 tight leptons and the minimum tight lepton Pt is greater than the minimum preselected lepton Pt.  
C++:

    if ( !( (psLeps.size() ==2 && tightLeps.size() == 2) || (psLeps.size() == 3 && tightLeps.size() == 2 && psLeps[2].obj.Pt() < tightLeps[1].obj.Pt() ) ) ) return false;

SQL:

    (1) CREATE view psLepSize_2lss_scale AS SELECT Run, Lumi, Event, SampleID FROM psLeps_scale GROUP BY Run, Lumi, Event, SampleID having count(run) =2;
    (2) CREATE view tightLepSize_2lss_scale AS SELECT Run, Lumi, Event, SampleID, MIN(Pt) AS minPt, MAX(Pt) AS maxPt FROM tightLeps_scale GROUP BY Run, Lumi, Event, SampleID having count(run) =2;
    (3) CREATE VIEW lepSize1_2lss_scale AS SELECT psLepSize_2lss_scale.Run, psLepSize_2lss_scale.Lumi, psLepSize_2lss_scale.Event, psLepSize_2lss_scale.SampleID  FROM psLepSize_2lss_scale JOIN tightLepSize_2lss_scale ON  psLepSize_2lss_scale.Run = tightLepSize_2lss_scale.Run AND psLepSize_2lss_scale.Lumi = tightLepSize_2lss_scale.Lumi AND  psLepSize_2lss_scale.Event = tightLepSize_2lss_scale.Event AND psLepSize_2lss_scale.SampleID = tightLepSize_2lss_scale.SampleID;
    (4) CREATE VIEW psLepSize2_2lss_scale AS SELECT Run, Lumi, Event, SampleID, MIN(Pt) as minPt FROM psLeps_scale GROUP BY Run, Lumi, Event, SampleID HAVING COUNT(Run) = 3;
    (5) CREATE VIEW lepSize2_2lss_scale AS SELECT v1.Run, v1.Lumi, v1.Event, v1.SampleID FROM psLepSize2_2lss_scale AS v1 JOIN tightLepSize_2lss_scale AS v2 ON v1.Run = v2.Run AND v1.Lumi = v2.Lumi AND v1.Event = v2.Event AND v1.SampleID = v2.SampleID WHERE v1.minPt < v2.minPt;
    (6) SELECT * FROM lepSize1_2lss_scale UNION ALL SELECT * FROM lepSize2_2lss_scale;

Explanation: I broke this query into a lot of views because of how complicated it is. (1) and (2) get the events with 2 preselected leptons and 2 tight leptons. (3) joins (1) and (2) to implement the 'and.' (4) gets the events with three preselected leptons. (5) joins (2) and (4) to implement the 'ands' on the right side of the C++ 'if statement. (6) uses 'union all' on (3) and (5) to implement the 'or.'
    