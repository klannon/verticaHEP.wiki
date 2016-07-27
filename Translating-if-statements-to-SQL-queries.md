# Translating if statements to SQL queries

##General rules
When ROOT code is accessing elements of an array, it is typically grabbing a max/min or summing a whole array. It is easier to look use aggregate functions to replicate what is being grabbed instead of individual elements. 

Ands (&&) from ROOT can be implemented with joins.

Ors (||) from ROOT can be implemented with union alls.


##Toy Examples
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

###Multiplying Aggregate
To multiply the values in a group by, use logs.  
General procedure in English:   
Check if the minimum of absolute value of the values to be multiplied is 0. If it is 0, the product is 0. Take the natural log of each of the absolute values of the values being multiplied. Add all of the natural logs. Count how many values to be multiplied are negative. If there is an odd number of negatives, the product is negative 1 times the exponential of the sum of the natural logs. If not, the product is the exponential of the sum of the natural logs.  
 
General procedure in math:   
If x,y, or z = 0, x*y*z = 0.  
If there is an odd number of negatives, x*y*z = -1 * Exp[ ln( |x| ) + ln( |y| ) + ln( |z| ) ]  
Otherwise, x*y*z = Exp[ ln( |x| ) + ln( |y| ) + ln( |z| ) ]  

General procedure in SQL:  

    Select Case when min = 0 Then 0
                when negatives%2 = 1 Then -1*Exp(logSum)
                else Exp(logSum) End
    from (Select Sum( Ln( Abs(x) ) ) as logSum,
                 Sum( Case when x < 0 Then 1
                           else 0 End) as negatives
                 Min( Abs(x) ) as min
           From table Group by column) as subquery;
 
English: Get the product of the Cos(Phi) of all jets within an event.  
Python:

    for entry in signalTree:
        cosPhi = 1
        for jet in entry.preselected_jets:
	    cosPhi = math.cos(jet.obj.Phi()) * cosPhi
 
        if entry.preselected_jets.size() != 0:   
    	   jetCosPhi.Fill(cosPhi)

SQL:

    SELECT Event, CASE WHEN min = 0 THEN 0 WHEN neg%2 =1 THEN -1*EXP(prod)  ELSE EXP(prod) END 
    FROM ( SELECT Event, SUM(LN(ABS(COS(Phi)))) AS prod, SUM(CASE WHEN COS(Phi)  < 0 THEN 1 ELSE 0 END) AS neg,
    MIN(ABS(COS(Phi))) as min FROM jets GROUP BY Event)subQ;

##Example translations from object and event selection
The code which does this can be found under verticaHEP/verticaScripts/skimmingPhase/scaleTests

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

**2nd if**  
English: Choose events where the 1st and 2nd charges tight lepton charges are the same. The '1st if' restricts us to events with 2 tight leptons so this is equivalent to choosing events where all of the tight lepton charges are the same.
C++:

    if (tightLeps[0].charge != tightLeps[1].charge) return false;

SQL:

    SELECT Run, Lumi, Event, SampleID, SUM(Charge) FROM tightLeps_scale GROUP BY Run, Lumi, Event, SampleID HAVING SUM(Charge) != 0
    
Explanation: Since charge is +/-1 and the 1st query chooses events with 2 tight leptons, if we sum all tight lepton charges in an event, our possible values are -2,0,2. If it is 0, the charges are different so we want a non-zero sum. This query by itself can have other possible sums but when it is later joined with the 1st one, all other events will be discarded. 

**3rd if**  
English: Chose events where isGsfCtfScPixChargeConsistent is true for all tight electrons.  
C++:

    for (auto &ele: tightEles) if (!(ele.isGsfCtfScPixChargeConsistent)) return false;

SQL:

    SELECT t1.Run, t1.Lumi, t1.Event, t1.SampleID, Sum(elec.isGsfCtfScPixChargeConsistent) from event_info_scale AS t1 LEFT OUTER JOIN tightMVABased_Electrons_scale AS elec ON t1.Run = elec.Run AND t1.Lumi = elec.Lumi AND t1.Event = elec.Event AND t1.SampleID = elec.SampleID  GROUP BY t1.Run, t1.Lumi, t1.Event, t1.SampleID HAVING SUM(elec.isGsfCtfScPixChargeConsistent) = COUNT(elec.Run) or COUNT(elec.Run) = 0;

Explanation: The trick to this query is that if the event has no tight electrons we still want that event. The left outer join with event_info ensures that we look at all events, not just events with electrons. I have stored Boolean values as 1 for true and 0 for false. If the sum of isGsfCtfScPixChargeConsistent is equal to the number of electrons in an event, isGsfCtfScPixChargeConsistent is true for all electrons.

**4th if**  
English: Choose events where chargeFlip is less than 0.2 for all muons.  
C++:

    for (auto &mu: tightMus) if (!(mu.chargeFlip < 0.2)) return false;

SQL:

    SELECT t1.Run, t1.Lumi, t1.Event, t1.SampleID FROM event_info_scale AS t1  LEFT OUTER JOIN  tightMVABased_Muons_scale AS mu ON t1.Run = mu.Run AND t1.Lumi = mu.Lumi AND t1.Event = mu.Event AND t1.SampleID = mu.SampleID GROUP BY t1.Run, t1.Lumi, t1.Event, t1.SampleID  HAVING MAX(mu.chargeFlip) < 0.2 or COUNT(mu.Run) = 0 ;

Explanation: Like the 3rd query, the trick is that if the event has no muons, we still want it. Using a left outer join with event_info ensures that we look at events with no muons. We want all muons to have chargeFlip less than 0.2. Therefore, we want the max chargeFlip to be less than 0.2.

**5th if**  
English: Choose events with more than 3 preselected jets.  
C++:

    if ( !( psJets.size()>3 ) ) return false;

SQL:

    SELECT Run, Lumi, Event, SampleID FROM preselected_jets_scale GROUP BY Run, Lumi, Event, SampleID HAVING COUNT(Run) > 3;

**6th if**  
English: Add the Lorentz vectors for preselected leptons and preselected jets and calculate the sum Pt. Calculate a variable using the sum Pt and met Pt. Choose events where that variable is greater than 0.2.  
C++:

    auto objs_for_mht = getsumTLV(psLeps,psJets);
    double MHT_handle = objs_for_mht.Pt();
    double metLD_handle = 0.00397*(met[0].obj.Pt()) + 0.00265*MHT_handle;
    if ( !(metLD_handle> 0.2) ) return false;

SQL:

    CREATE VIEW sumTLVPt_2lss_scale AS SELECT v1.Run, v1.Lumi, v1.Event, v1.SampleID, |/((v1.sumPx+v2.sumPx)^2 + (v1.SumPy+v2.sumPy)^2) AS MHT_handle FROM  (SELECT Run, Lumi, Event, SampleID,  SUM(Px) AS sumPx, SUM(Py) AS sumPy FROM psLeps_scale GROUP BY Run, Lumi, Event, SampleID) AS v1 FULL JOIN (SELECT Run, Lumi, Event, SampleID,  SUM(Px) As sumPx, SUM(Py) AS sumPy FROM preselected_jets_scale GROUP BY Run, Lumi, Event, SampleID) AS v2 ON v1.Run = v2.Run AND v1.Lumi = v2.Lumi AND v1.Event = v2.Event AND v1.SampleID = v2.SampleID;
    SELECT t1.Run, t1.Lumi, t1.Event, t1.SampleID FROM event_info_scale AS t1 JOIN sumTLVPt_2lss_scale AS t2 ON t1.Run = t2.Run AND t1.Lumi = t2.Lumi AND t1.Event = t2.Event AND t1.SampleID = t2.SampleID WHERE (0.00397*T1.metPt + 0.00265*t2.MHT_handle) >0.2;

Explanation: I think I made this unnecessarily complicated. Here is what's happening though. Two sub-queries are used to get the sum Px and sum Py for preselected leptons and preselected jets. A full join is used on those two sub-queries to handle the possibility of an event not having any preselected leptons or any preselected jets. The second query calculates a variable that must be greater than 0.2.  
Things that could be fixed: sub-queries are probably unnecessary. Should be able to just use group by and sum. A full join is probably unnecessary. We know that the events we want will have leptons. A left outer join of leptons on jets should work.

**7th if**  
English: Choose events where the max tight lepton Pt is greater than 20 and the second highest tight lepton Pt is greater than 10. Instead of second highest, we could use minimum Pt because we know that we will have two tight leptons.  
C++:

    if ( !(tightLeps[0].obj.Pt()>20 && tightLeps[1].obj.Pt()>10) ) return false;

SQL:

    CREATE VIEW tightLepPt_2lss_scale AS SELECT Run, Lumi, Event, SampleID FROM tightLeps_scale WHERE Pt > 10 GROUP BY Run, Lumi, Event, SampleID HAVING COUNT(Run) >= 2 AND MAX(Pt) > 20;

**8th if**  
English: Choose events where the sum of the tight leptons Pt and met Pt is greater than 100.  
C++:

    if ( !((tightLeps[0].obj.Pt() + tightLeps[1].obj.Pt() + met[0].obj.Pt())>100.) ) return false;

SQL:

    SELECT v1.Run, v1.Lumi, v1.Event, v1.SampleID FROM tightLepSize_2lss_scale AS v1 JOIN event_info_scale AS v2 ON v1.Run = v2.Run AND v1.Lumi = v2.Lumi AND v1.Event = v2.Event AND v1.SampleID = v2.SampleID WHERE( v1.minPt + v1.maxPt + v2.metPt ) > 100;

Explanation: A join with event_info is needed to get met Pt. tightLepSize_2lss was used because it already has min and max Pt but sum(tight lepton Pt) could also be used because we will later join with a query that restricts us to events with two tight leptons.

**9th if**  
English: If an event has 2 tight selection, select it if only the vetoZmass-91.2 is greater than 10.  
C++:

       if (tightEles.size() ==2 )
       {
         double vetoZmass = pickFromSortedTwoObjKine(psEles,"mass",1,91.2);
         if ( !(fabs(vetoZmass-91.2)>10) ) return false;     

SQL:

    (1) CREATE VIEW tightElecSize_2lss_scale AS SELECT Run, Lumi, Event, SampleID FROM tightMVABased_electrons_scale GROUP BY Run, Lumi, Event, SampleID HAVING COUNT(Run) = 2;
    (2) CREATE VIEW vetoZmass_2lss_scale1 AS SELECT t1.Run, t1.Lumi, t1.Event, t1.SampleID FROM tightElecSize_2lss_scale AS t1 JOIN preselected_electrons_scale AS t2 ON t1.Run = t2.Run AND t1.Lumi = t2.Lumi AND t1.Event = t2.Event AND t1.SampleID = t2.SampleID GROUP BY t1.Run, t1.Lumi, t1.Event, t1.SampleID HAVING ABS((|/ABS((SUM(t2.En)^2 - (SUM(t2.Px)^2 + SUM(t2.Py)^2 + SUM(t2.Pz)^2)) )) - 91.2) > 10;
    (3) CREATE VIEW vetoZmass_2lss_scale2 AS SELECT t1.Run, t1.Lumi, t1.Event, t1.SampleID FROM event_info_scale AS t1 LEFT OUTER JOIN tightMVABased_electrons_scale AS t2 ON t1.Run = t2.Run AND t1.Lumi = t2.Lumi AND t1.Event = t2.Event AND t1.SampleID = t2.SampleID GROUP BY t1.Run, t1.Lumi, t1.Event, t1.SampleID HAVING COUNT(t2.Run) != 2;
    (4) SELECT * FROM vetoZmass_2lss_scale1 UNION ALL SELECT * FROM vetoZmass_2lss_scale2;

Explanation: This one probably has a lot of room for optimization. (1) Gets the events with 2 tight electrons. (2) Uses a join with (1) to look at the event with 2 tight electrons and calculates the vetoZmass - 91.2. (3) Finds all events which do not have 2 tight electrons. (4) Selects events which pass the vetoZmass check and all others that do not have 2 tight electrons.
     