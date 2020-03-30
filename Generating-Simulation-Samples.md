The generation of simulation samples is done mainly by the Geant4 package with several additions stored in the `SimApplication` module of ldmx-sw. However, you do not need to know the simulation to this level of depth. The `Simulator` producer in the `SimApplication` module is your messenger to run the simulation. Here, I will go through its basic usage. For more information about _all_ of the available parameters, please see the documentation on [Configuring the Simulation](https://github.com/LDMX-Software/ldmx-sw/wiki/Configuring-the-Simulation).

### Basic Usage
Running the simulation is just like any other producer in ldmx-sw. In your python configuration script, it is _required_ that you have the following lines (or equivalent):
```python
# p is a Process created earlier in your py config script
p.libraries.append( "libSimApplication.so" ) #ldmx-app needs to know where to find the Simulator
mySimulator = ldmxcfg.Producer( "mySimulator" , "ldmx::Simulator" ) #create the simulator object
```
You can write your own detector description in the gdml format (if you want), but ldmx-sw already comes with several versions of the LDMX detector description. These versions are installed with it and can be accessed with some python (+ cmake!) magic:
```python
from LDMX.Detectors.makePath import *
mySimulator.parameters[ "detector" ] = makeDetectorPath( "ldmx-det-full-v12-fieldmap-magnet" )
# you can choose any of the names of the directories in the Detectors/data directory to input to this python function
```
Okay, `mySimulator` now is created and has been given a path to an LDMX detector description.
What else is needed? Well, we need _at least_ one more thing. We need to tell the simulation _how_ to start the simulation. In Geant4 speak, this is called a "Primary Generator". In ldmx-sw, we already have several generators defined (more details on [Configuring the Simulation](https://github.com/LDMX-Software/ldmx-sw/wiki/Configuring-the-Simulation)), but for this simple example, we will just import a standard generator.
```python
from LDMX.SimApplication import generators
mySimulator.parameters[ "generators" ] = [ generators.farUpstreamSingle4GeVElectron() ]
```
Now you can add `mySimulator` to the process sequence:
```python
# p is a Process created earlier in your py config script
p.sequence = [ 
mySimulator 
#other processors?
]
```
Remember to tell the process how many events to simulate and where to put them:
```python
p.maxEvents = 10
p.outputFiles = [ "mySimulatorOutput.root" ]
```

Run: `ldmx-app myConfig.py`

### More Advanced Details
As I said earlier, you can definitely see all of the capabilities of `Simulator` by looking at the parameters that are available in the documentation (linked above). Two parameters that I would like to point out is `preInitCommands` and `postInitCommands`. These parameters are given directly to the Geant4 UI as a string, so you can still access Geant4 directly using these commands.

The hope is to remove any need for Geant4-style messengers inside of ldmx-sw, but we also don't want to re-write all of Geant4, so we provide this method for accessing the simulation library directly.

---
### Simple Configuration
Here is a simple configuration file that should generate a sample of 10 events without any biasing or signal and reconstructs the ECal and HCal hits.
```python
#simpleSim.py

# need the configuration python module
from LDMX.Framework import ldmxcfg

# Create the necessary process object (call this pass "sim")
p = ldmxcfg.Process( "sim" )

# Define necessary libraries that need to be loaded for these processors
p.libraries = [
    "libEventProc.so", #to load hcalDigis
    "libEcal.so", #to load Ecal processors
    "libSimApplication.so" #to load the Simulator
]

# import a template simulator and change some of its parameters
from LDMX.SimApplication.examples import basicOneElectron

# import template reconstruction processors
from LDMX.Ecal.ecalDigis import ecalDigis
from LDMX.Ecal.ecalRecon import ecalRecon
from LDMX.EventProc.hcalDigis import hcalDigis

# tell the process what sequence to do the processors in
p.sequence = [
    basicOneElectron(),
    ecalDigis, ecalRecon
    hcalDigis
]

# During production (simulation), maxEvents is used as the number
# of events to simulate.
# Other times (like when analyzing a file), maxEvents is used as
# a cutoff to prevent ldmx-app from running over the entire file.
p.maxEvents = 10

# how frequently should the process print messages to the screen?
p.logFrequency = 1

# give name of output file
p.outputFiles = [ "output.root" ]

# print process object to make sure configuration is correct
# at beginning of run
print p
```