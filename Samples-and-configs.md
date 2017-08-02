The page gathers information about the ntuples.  
When producing, please run `git log` and record the branch/commit being used, then copy/paste the configs into a copy of the template below. For this, `cat blah.mac|grep -v "#"` is useful.  

### 2017-template [ldmx-sw, xxxx, sim]
< short description here>  
Commit:  xxx  
Locations:  
`/nfs/slac/g/ldmx/data/mc/`  
Filters: xxx  
Tracks saved: xxx  
N events: xxx  
  
Sim config
````
xxx
````
Recon config
````
xxx
````

### 2017 August 1 [ldmx-sw, Iss323, signal]
v3 signal samples with magnet and scoring planes  
Commit:  Iss323  
Locations:  
`/nfs/slac/g/ldmx/data/mc/v3-magnet/4pt0_gev_v3_magnet_signal_mc/sim/`  
Filters: xxx  
Tracks saved: xxx  
N events: xxx  
  
Sim config
````
xxx
````
Recon config
````
xxx
````

### 2017 July 30 [ldmx-sw, v3 Iss323, sim+recon]
1M PN events, all PN tracks saved, for gap testing. Gaps of 0, 1, 3, 5mm.  
Commit:  Iss323 branch  
Locations:  
`/nfs/slac/g/ldmx/data/mc/4pt0_gev_e_ecal_pn_v3_allPNtracks`  
Filters: Brem and PN  
Tracks saved: All PN  
N events: 1M for each gap size  
  
Sim/Recon config
````
See below "2017 July 22, v2 Ecal PN"
````

### 2017 July 22, v3 validation [ldmx-sw, v3-dev, sim+recon]
v3 Ecal PN validation sample with scoring planes  
Commit:  xxx  
Locations:  
`/nfs/slac/g/ldmx/data/mc/validation/4pt0_gev_e_ecal_pn_v3_validation/{sim,recon}`  
Filters: xxx  
Tracks saved: xxx  
N events: 1M  
  
Sim config
````
xxx
````
Recon config
````
xxx
````

### 2017 July 22, v2 Ecal PN [ldmx-sw, master, sim + PN-only recon]
Commit: custom. master + Iss314 (biasWrapper fix) + Iss 299 (new ParticleType enum) + new PN processor code  
Locations:  
`/nfs/slac/g/ldmx/data/mc/4pt0_gev_e_ecal_pn_v2_newProcessTypeIss314_allPNtracks/{sim,recon}`  
Filters: TargetBrem and Ecalprocess  
Tracks saved: standard + all PN mothers and daughters  
N events: 1M  

Sim config
````
/persistency/gdml/read detector.gdml

/random/setSeeds 9644 598

/ldmx/biasing/enable
/ldmx/biasing/particle gamma
/ldmx/biasing/process photonNuclear
/ldmx/biasing/volume ecal
/ldmx/biasing/xsec 1000
/ldmx/biasing/threshold 2500

/run/initialize

/gun/particle e-
/gun/energy 4 GeV
/gun/position 0. 0. -0.55 mm
/gun/direction 0. 0. 4.0 GeV

/ldmx/plugins/load TrackFilterPlugin
/ldmx/plugins/TrackFilterPlugin/verbose 2

/ldmx/plugins/TrackFilterPlugin/process photonNuclear true
/ldmx/plugins/TrackFilterPlugin/action pre
/ldmx/plugins/TrackFilterPlugin/create PNFilter
/ldmx/plugins/TrackFilterPlugin/threshold 0 MeV
/ldmx/plugins/TrackFilterPlugin/pdgid 22
/ldmx/plugins/TrackFilterPlugin/process photonNuclear true
/ldmx/plugins/TrackFilterPlugin/action post
/ldmx/plugins/TrackFilterPlugin/create PNParentFilter

/ldmx/plugins/TrackFilterPlugin/print

/ldmx/plugins/load TargetBremFilter libBiasing.so
/ldmx/plugins/TargetBremFilter/volume target_PV
/ldmx/plugins/TargetBremFilter/recoil_threshold 1500
/ldmx/plugins/TargetBremFilter/brem_threshold 2500

/ldmx/plugins/load EcalProcessFilter libBiasing.so
/ldmx/plugins/EcalProcessFilter/volume ecal

/ldmx/plugins/load EventPrintPlugin
/ldmx/plugins/EventPrintPlugin/modulus 1000

/ldmx/persistency/root/verbose 2
/ldmx/persistency/root/file ldmx_sim_events.root

/run/beamOn 1000

````
Recon config
````
#
# Sample configuration file that can be used to run the PN re-weighting
# processor.
#

import sys

# we need the ldmx configuration package to construct the object
from LDMX.Framework import ldmxcfg

# first, we define the process, which must have a name which identifies this
# processing pass ("pass name").  Usually, this is set to recon.
p = ldmxcfg.Process("recon")

# Currently, we need to explicitly identify plugin libraries which should be
# loaded.  In future, we do not expect this be necessary
p.libraries.append("libEventProc.so")

# Load the PN re-weighting processor
pn_reweight = ldmxcfg.Producer("pn_reweight", "ldmx::PnWeightProcessor")

# Set the W threshold above which an event will be re-weighted.  For the
# definition of W, see the processor.
pn_reweight.parameters["w_threshold"] = 1150.
pn_reweight.parameters["w_theta"] = 100.

# Define the sequence of event processors to be run
p.sequence = [pn_reweight]

# Provide the list of input files to run on
p.inputFiles=["current_ldmx_sim_events.root"]

# Provide the list of output files to produce, either one to contain the results of all input files or one output file name per input file name
p.outputFiles=["ldmx_recon_events.root"]

# Utility function to interpret and print out the configuration to the screen
p.printMe()
````

### 2017-template