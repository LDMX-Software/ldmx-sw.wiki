The page gathers information about the ntuples.  
When producing, please run `git log` and record the branch/commit being used, then copy/paste the configs into a copy of the template below.  

### 2017-template [ldmx-sw, master xxxxxx, sim]
< short description here>
Locations: `/nfs/slac/g/ldmx/data/mc/`  
Filters: xxx  
Tracks: xxx  
  
Sim config
````
xxx
````
Recon config
````
xxx
````

### 2017-07-17 [ldmx-sw, master 2895939, sim and reco]
PN-biased  
Locations: `/nfs/slac/g/ldmx/data/mc/TBD`  
Filters: Target brem 2500, ecal PN  
Tracks: PN relevant  
  
Sim config
````bash
# sources:
#   asst slack/software-dev, convos
#   https://github.com/LDMXAnalysis/ldmx-sw/blob/master/SimApplication/data/g4macros/*

### Load detector description from symlink
/persistency/gdml/read detector.gdml

### Set/reuse rnd seeds for reproducibility
/random/setSeeds 9644 598
#/random/setSeeds 77766 23465
#/ldmx/generators/root/open /u/br/omoreno/ldmx/data/mc/4pt0_gev_electrons_ecal_photonuc_v2_fieldmap/4pt0_gev_electrons_ecal_photonuc_v2_fieldmap_skim.root
#/ldmx/generators/root/useSeed

### Deprecated biasing method
#/ldmx/plugins/load PhotonuclearXsecBiasingPlugin
#/ldmx/plugins/PhotonuclearXsecBiasingPlugin/xsecFactor 1000

### Enable biasing and set parameters
#  electronNuclear, GammaToMuPair
#  Ecal, target
#  gamma, e-
/ldmx/biasing/enable
/ldmx/biasing/particle gamma
/ldmx/biasing/process photonNuclear
/ldmx/biasing/volume ecal
/ldmx/biasing/xsec 1000
/ldmx/biasing/threshold 2500

/run/initialize
### Set gun parameters
/gun/particle e-
/gun/energy 4 GeV
# just upstream of target
/gun/position 0. 0. -0.55 mm
/gun/direction 0. 0. 4.0 GeV
# OR upstream of tagging tracker, 4 GeV specific (bends in magnet -> aligned at target)
#/gun/position -27.926 5 -700 mm
#/gun/direction 0.3138 0 3.9877 GeV

### Save tracks passing below filters
#  https://github.com/LDMXAnalysis/ldmx-sw/wiki/Track-Filtering-Documentation
/ldmx/plugins/load TrackFilterPlugin
/ldmx/plugins/TrackFilterPlugin/verbose 4

# Save __all__ tracks
#/ldmx/plugins/TrackFilterPlugin/pass
#/ldmx/plugins/TrackFilterPlugin/create SaveAllTracks

# Save __all__ tracks to and from PN reactions
/ldmx/plugins/TrackFilterPlugin/process photonNuclear true
/ldmx/plugins/TrackFilterPlugin/action pre
/ldmx/plugins/TrackFilterPlugin/create PNFilter
#
/ldmx/plugins/TrackFilterPlugin/threshold 0 MeV
/ldmx/plugins/TrackFilterPlugin/pdgid 22
/ldmx/plugins/TrackFilterPlugin/process photonNuclear true
/ldmx/plugins/TrackFilterPlugin/action post
/ldmx/plugins/TrackFilterPlugin/create PNParentFilter

# Save neutrons above 10 MeV KE from PN reactions
/ldmx/plugins/TrackFilterPlugin/threshold 10 MeV
/ldmx/plugins/TrackFilterPlugin/pdgid 2112
/ldmx/plugins/TrackFilterPlugin/process photonNuclear true
/ldmx/plugins/TrackFilterPlugin/action pre
/ldmx/plugins/TrackFilterPlugin/create NeutronFilter
#/ldmx/plugins/TrackFilterPlugin/print NeutronFilter

# Save protons above 10 MeV KE from PN reactions
/ldmx/plugins/TrackFilterPlugin/threshold 10 MeV
/ldmx/plugins/TrackFilterPlugin/pdgid 2212
/ldmx/plugins/TrackFilterPlugin/process photonNuclear true
/ldmx/plugins/TrackFilterPlugin/action pre
/ldmx/plugins/TrackFilterPlugin/create ProtonFilter
#/ldmx/plugins/TrackFilterPlugin/print ProtonFilter

# Save all gamma parents of PN secondaries over 100 MeV
/ldmx/plugins/TrackFilterPlugin/threshold 100 MeV
/ldmx/plugins/TrackFilterPlugin/pdgid 22
/ldmx/plugins/TrackFilterPlugin/parent photonNuclear true
/ldmx/plugins/TrackFilterPlugin/action post
/ldmx/plugins/TrackFilterPlugin/create PNParentFilter
#/ldmx/plugins/TrackFilterPlugin/print PNParentFilter

# list active filter chains
/ldmx/plugins/TrackFilterPlugin/print

### Skimming filters
# Filter events with brem in target
/ldmx/plugins/load TargetBremFilter libBiasing.so
#/ldmx/plugins/TargetBremFilter/kill_recoil
/ldmx/plugins/TargetBremFilter/volume target_PV
/ldmx/plugins/TargetBremFilter/recoil_threshold 1500
/ldmx/plugins/TargetBremFilter/brem_threshold 2500

# Filter events with PN process in ecal
/ldmx/plugins/load EcalProcessFilter libBiasing.so
/ldmx/plugins/EcalProcessFilter/volume ecal
#/ldmx/plugins/EcalProcessFilter/bound_volume target_PV

### Cout small status every nEvents
/ldmx/plugins/load EventPrintPlugin
/ldmx/plugins/EventPrintPlugin/modulus 100

### Set verbosity and output file  
/ldmx/persistency/root/verbose 2
/ldmx/persistency/root/file photonuc_biasing_test_RENAMEME.root

# Verbosity of Bertini cascade
/process/had/cascade/verbose 3

### Run nEvents
/run/beamOn 1000

````
Recon config
```` python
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
p.inputFiles=["ldmx_sim_events.root"]

# Provide the list of output files to produce, either one to contain the results of all input files or one output file name per input file name
p.outputFiles=["ldmx_recon_events.root"]

# Utility function to interpret and print out the configuration to the screen
p.printMe()
````
