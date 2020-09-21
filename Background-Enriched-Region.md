For studying how much MET filters are good at rejecting noise, we need to specify the phase spaces properly which depend on the filters themselves. The conditions based on different filters are listed below:  

- **`GlobalTightHalo` and `GlobalSuperTightHalo` filters**  
   - MET > 200 GeV
   - Number of Jet (with pt > 200 GeV) == 1
   - |Jet &eta;| < 2.4 &nbsp; &rarr; &nbsp; central Jets 
   - Jet CHEF < 0.01
   - |MET &phi;| < 0.2 OR |MET &phi;| > 2.9
   - No additional Jet with pt > 25 GeV
<br/>

- **`BadPFMuon` filter**  
   - MET > 200 GeV
   - Number of Muons (with pt > 200 GeV) == 1
   - No additional Muons with pt > 10 GeV
   - &Delta;&phi; (MET, Muon) > 3.0
   - No additional Jet with pt > 25 GeV
<br/>

- **`BadChargedCandidate` filter**
   - MET > 500 GeV
   - Number of PF Candidate (with pt > 500 GeV and with |PdgId| == 211) == 1
   - &Delta;&phi; (MET, PF Candidate) > 3.0
<br/>

- **`EcalBadCalibration` filter**
   - MET > 200 GeV
   - Number of Jet (with pt > 200 GeV) == 1
   - 2.5 < |Jet 𝜂| < 3.0
   - Jet NEEF > 0.9
   - &Delta;&phi; (MET, Jet) >= 3.0
   - No additional Jet with pt > 25 GeV
<br/>

- **`HBHENoise` and `HBHEIsoNoise` filters**
   - MET > 200 GeV
   - Number of Jet (with pt > 200 GeV) == 1
   - |Jet &eta;| < 3.0
   - Jet NHEF > 0.9
   - &Delta;&phi; (MET, Jet) > 3.0
   - No additional Jet with pt > 25 GeV
<br/>

- **Other filters**
   - MET > 200 GeV
