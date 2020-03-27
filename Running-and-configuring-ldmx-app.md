The `ldmx-app` application is used for simulation, reconstruction, and analysis of data from the LDMX experiment.  The application receives its configuration for a given purpose by interpreting a python script which contains instructions about what C++ code to run and what parameters to run.  The python script is _not_ run for each event, but instead is used to determine the configuration of the C++ code which is run for each event.

## Brief summary of running `ldmx-app`

From the commandline, the application is run as follows:

    $ ldmx-app [application arguments] {configuration_script.py} [arguments for configuration script]

The configuration script language is discussed in more detail below.

### Application arguments

Application arguments affect the overall behavior of the `ldmx-app` application.  Currently, none are defined, but they could include controls on the logging output for example.

### Configuration script arguments

Arguments after the `.py` file on the commandline will be passed to the script as normal arguments to the python script.  These can be used in many ways to adjust the behavior of the script.  Some examples are given below in the Tips and Tricks section.

# The Configuration Script

## An example configuration script
```python
#!/usr/bin/python

import sys

# we need the ldmx configuration package to construct ldmx objects
from LDMX.Framework import ldmxcfg

# first, we define the process, which must have a name which identifies this
# processing pass ("pass name").
p=ldmxcfg.Process("practice")

# Currently, we need to explicitly identify plugin libraries which should be
# loaded.  In future, we do not expect this be necessary
p.libraries.append("libEventProc.so") #reconstruction processors
p.libraries.append("libEcal.so") #ECal reconstruction processors
p.libraries.append("libSimApplication.so") #simulation processor

# load the template reconstruction configuration from its python file
#    these templates define sensible default values for the parameters for these processors
from LDMX.Ecal.ecalDigis import ecalDigis
from LDMX.Ecal.ecalRecon import ecalRecon
from LDMX.EventProc.hcalDigis import hcalDigis

# But you can still change parameters if you want to
#   change the noise level in the HCal (for testing)
hcalDigis.parameters["meanNoise"] = 1.5
    
# load a simulator template to generate the simulated events
from LDMX.SimApplication.basicOneElectron import basicOneElectron
basicOneElectron.parameters[ "detector" ] = "detector.gdml" #need to provide path to detector description
basicOneElectron.parameters[ "runNumber" ] = 1 #need to provide a number identifying this sim run
        
# set the maximum number of events to process
p.maxEvents=1000

# Define the sequence of event processors to be run
p.sequence=[ basicOneElectron , hcalDigis , ecalDigis , ecalRecon ]

# Provide the list of output files to produce
#   When using the simulator to produce events, only one output file is necessary
p.outputFiles=["ldmx_basicOneElectron_events.root"]

# Utility function to interpret and print out the configuration to the screen
p.printMe()
```

In order for the above python configuration to run properly, you will need to soft-link the detector description and magnetic field map to your current working directory.
```bash
ln -s <path-to-ldmx-sw-install>/data/fieldmap/Bmap* .
ln -s <path-to-ldmx-sw>/Detectors/data/ldmx-det-full-v12-fieldmap-magnet/* .
```

## The Process Object

The Process object represents the overall processing step.  It **must be included** in any `ldmx-app` configuration.  When the Process is constructed, the user must provide a processing pass name.  This processing pass name is used to identify the products in the data file and cannot be repeated when later processing the same file.  The pass name is useful when a file has been processed multiple times -- for example, when reprocessing a file with new calibration constants. 

In the example above, the pass name is `practice`, so the line which constructs the Process is:
```python
p = ldmxcfg.Process("practice")
```

## Tips and Tricks

There are two simple and very helpful features of using a python script as our configuration file.
Firstly, python has a very easy-to-use [argument parsing library](https://docs.python.org/3/library/argparse.html). This library can be used within an ldmx-sw configuration script in order to change the parameters you are passing to the processors or even to change which processors you use.

Secondly, python has good libraries for working with your operating system: `os` and `sys`. These libraries can mainly be used to work with getting paths to files which is helpful for running over all the files in a given directory:
```python
p.inputFiles = [f for f in os.listdir(myDirectory) if os.path.isfile(os.path.join(mypath, f))]
```
or formatting the output file name to correspond to the input with some prefix or suffix:
```python
p.outputFiles = [ 'myPrefix_' + p.inputFiles[0].replace( '.root' , '' ) + '_mySuffix' + '.root' ]
```
