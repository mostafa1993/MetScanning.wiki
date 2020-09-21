For studying the efficiency and the mistag rate of MET filters we need to specify the phase spaces properly which highly depends on the dataset. the conditions are listed below:  

- Applying Jet ID ([TWiki page](https://twiki.cern.ch/twiki/bin/viewauth/CMS/JetID))
   - 2016: Loose WP
   - 2017: TightLepVeto WP
   - 2018: TightLepVeto WP
<br/>

- Applying Medium WP for Muon ID ([TWiki page](https://twiki.cern.ch/twiki/bin/view/CMS/SWGuideMuonIdRun2#Medium_Muon))

- Applying Tight WP in PF Isolation for Muon ([TWiki page](https://twiki.cern.ch/twiki/bin/viewauth/CMS/SWGuideMuonIdRun2#Particle_Flow_isolation))
<br/>

- **Conditions for JetHT dataset**
   - Number of Jets (with pt > 200 GeV) >= 2
   - &Delta;&phi; > 2.9
   - 0.8 < pt(j1) / pt(j2) <1.2
   - PF MET < 100 GeV
<br/>

- **Conditions for DoubleMuon dataset**
   - Number of Muons (with pt > 30 GeV) == 2
   - 81 GeV < Inv. Mass of Muons system < 101 GeV
   - PF MET < 50 GeV
<br/>

- **Conditions for EGamma and Single Electron datasets**
   - Number of Electrons (with pt > 30 GeV) == 2
   - 81 GeV < Inv. Mass of Electrons system < 101 GeV
   - PF MET < 50 GeV
<br/>

- **Conditions for SingleMuon dataset**
   - Number of Muons (with pt > 30 GeV) == 1
   - Transvers mass of (Muon + PF MET) system < 120 GeV
   - PF MET < 100 GeV
<br/>

- **Conditions for MC datasets**
   - MET < 100 GeV
