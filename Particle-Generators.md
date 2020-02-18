This page documents the various ways one can generate particles in ldmx-sw.  Particle generation and simulation is done via GEANT4 and is steered by the ldmx-sw producer `Simulator`. If you are unfamiliar with how to generate a simple sample using `Simulator`, please look at [Generating Simulation Samples](https://github.com/LDMX-Software/ldmx-sw/wiki/Generating-Simulation-Samples).

"Primary generators" generate the primary (e.g. input) particles for an event.  There are a number of primary generators included with ldmx-sw and a few common settings that affect all of them.

_Reminder_: If you want a parameter named `pName` to have value `pVal`, you would have the following line in your python configuration file:
```python
mySimulator.parameters[ pName ] = pVal
```

## Common settings

These settings are common to all the different primary generators.

### Beamspot

This parameter controls the smearing of the beamspot size for incoming particles.

 Name | Type | Description 
--- | --- | ---
 `beamspotSmear` | vector of doubles | vector of size 2 or 3 that lists the half widths in the coordinate directions (x,y,z) 

### Pileup 

Pileup is generated using the multi-particle generator.  See more documentation in the section dedicated to it.  
This functionality can be used with other particle generators, for example, the LHE inputs.  This is such that one can add pileup to signal simulation.  

## LHE input

LHE files can be read in as input, for example in the case of signal simulation.

 Name | Type | Description 
--- | --- | ---
`lheFilePath` | string | path to lhe file that should be read in as primaries

## ROOT input

ROOT input takes an existing simulation output file and uses it as input.  The typical use case is to re-simulate a file with more information or filtering.  This requires the saving and re-initiating of the random seed.  N.B. If you want to _exactly_ resimulate an event, you need to be using the exact same geometry as was used to generate the original event.

 Name | Type | Description 
--- | --- | ---
`rootReSimPath` | string | path to root file to use as input
`rootPrimaryGenRunMode` | integer | either totally re-sim the event (0) or re-sim from ECal Scoring Planes (1)
`rootPrimaryGenUseSeed` | integer | if greater than zero, use random seed read in from input file

## Multi-particle gun

The multi-particle gun shoots multiple versions of the same particle with possibility to shoot a Poisson-distributed number of those particles per event.

 Name | Type | Description 
--- | --- | ---
`mpgNparticles` | integer | number of particles to fire (mean if Poisson is enabled)
`mpgEnablePoisson` | integer | if greater than zero, enable Poisson variation in number of particles
`mpgPdgID` | integer | PDG ID of particle to fire with gun
`mpgVertex` | vector of doubles | vector of size three that specifies starting position of particles [mm]
`mpgMomentum` | vector of doubles | vector of size three that specifies initial momentum of particles [MeV]

---
### Extra Geant4 Commands
You may want to pass a command directly to Geant4 and there isn't a parameter defined in `Simulator` to do it. You can then use the following two parameters.

 Name | Type | Description 
--- | --- | ---
`preInitCommands` | vector of strings | Geant4 commands to run before the `/run/initialize` command
`postInitCommands` | vector of strings | Geant4 commands to run after the `/run/initialize` command
