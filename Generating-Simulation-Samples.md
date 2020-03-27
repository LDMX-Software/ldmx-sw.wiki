The generation of simulation samples is done mainly by the Geant4 package with several additions stored in the `SimApplication` module of ldmx-sw. However, you do not need to know the simulation to this level of depth. The `Simulator` producer in the `SimApplication` module is your messenger to run the simulation. Here, I will go through its basic usage. For more information, please see the documentation on [Configuring the Simulation](https://github.com/LDMX-Software/ldmx-sw/wiki/Configuring-the-Simulation).

### Basic Usage
Running the simulation is just like any other producer in ldmx-sw. In your python configuration script, it is _required_ that you have the following lines (or equivalent):
```python
# p is a Process created earlier in your py config script
p.libraries.append( "libSimApplication.so" ) #ldmx-app needs to know where to find the Simulator
mySimulator = ldmxcfg.Producer( "mySimulator" , "ldmx::Simulator" ) #create the simulator object
mySimulator.parameters[ "detector"  ] = "detector.gdml" #you must tell the simulator where the detector description is
mySimulator.parameters[ "runNumber" ] = 1 #you must define a run number

p.maxEvents = 5 #how many events to simulate?
```
You can write your own `detector.gdml` file (if you want), but ldmx-sw already comes with several versions of the LDMX detector description. You should sym-link the detector description and magnetic field map to your working directory so that `ldmx-app` can read them.
```bash
ln -s <path-to-ldmx-sw>/Detectors/data/ldmx-det-full-v12-fieldmap-magnet/* .
ln -s <path-to-ldmx-sw-install>/data/fieldmap/* .
```

These lines will _not_ produce any results. Why? Because we haven't told the simulator to do anything! We need to tell the simulator what kind of primaries to generate at the beginning of each event. There are a lot of options in ldmx-sw, but since this is the basics, you can look at `SimApplication/python/basicOneElectron.py` to see a basic particle gun that fires one 4GeV electron from upstream of the target in such a way that the magnetic field curves it into the target. You can also load this simulator into your python script right away:
```python
p.libraries.append( "libSimApplication.so" )
from LDMX.SimApplication.basicOneElectron import basicOneElectron
basicOneElectron.parameters[ "detector"  ] = "detector.gdml" #still need to give a detector and run number
basicOneElectron.parameters[ "runNumber" ] = 1
```
Now you can add your simulator to the process sequence and run your config script through `ldmx-app`:
```python
p.sequence = [ 
mySimulator 
#other processors?
]
```
Run: `ldmx-app myConfig.py`

### More Advanced Details
As I said earlier, you can definitely see all of the capabilities of `Simulator` by looking at the parameters that are available in the documentation (linked above). Two parameters that I would like to point out is `preInitCommands` and `postInitCommands`. These parameters are given directly to the Geant4 UI as a string, so you can still access Geant4 directly using these commands.

The hope is to remove any need for Geant4-style messengers inside of ldmx-sw, but we also don't want to re-write all of Geant4, so we provide this method for accessing the simulation library directly.

---
### Simple Configuration
Here is a simple configuration file that should generate a sample of 10 events without any biasing or signal and reconstructs the ECal and HCal hits. Make sure to sym-link the detector gdml files and the magnetic field map dat file to your current directory before running `ldmx-app simpleSim.py`.
```python
#simpleSim.py
from LDMX.Framework import ldmxcfg

p = ldmxcfg.Process( "sim" )

p.libraries.append( "libEventProc.so" ) #to load hcalDigis
p.libraries.append( "libEcal.so" ) #to load Ecal processors
p.libraries.append( "libSimApplication.so" ) #to load the Simulator

from LDMX.SimApplication.basicOneElectron import basicOneElectron
basicOneElectron.parameters[ "detector"  ] = "detector.gdml"
basicOneElectron.parameters[ "runNumber" ] = 1

from LDMX.Ecal.ecalDigis import ecalDigis
from LDMX.Ecal.ecalRecon import ecalRecon

from LDMX.EventProc.hcalDigis import hcalDigis

p.sequence = [
    basicOneElectron,
    ecalDigis, ecalRecon
    hcalDigis
]

p.maxEvents = 10

p.logFrequency = 1

p.outputFiles = [ "output.root" ]

p.printMe()
```