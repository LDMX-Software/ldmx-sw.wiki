This page details all of the parameters you can use to tune the simulation to behave how you want it to.

_In Development, check back shortly_

General
---

Like any other Producer, the simulation is configured by passing parameters to it in the python configuration file.
```python
simulation.parameters[ "parameterKey" ] = parameterValue
```
The parameter keys, types, accessing locations, and descriptions are documented on this page.
A minimal working example is (for example) displayed on [Generating Simulation Samples](https://github.com/LDMX-Software/ldmx-sw/wiki/Generating-Simulation-Samples).

Parameter | Type | Accessed By | Description
--- | --- | --- | ---
`detectorPath` | string | Simulator | Full path to detector gdml description
`description` | string | Simulator | Concise phrase describing this simulation in a human-readable way
`runNumber` | int | Simulator | Unique number identifying this run
`verbosity` | int | Simulator | Integer flag describing how verbose to be
`scoringPlanes` | string | Simulator | Full path to scoring plane gdml description
`randomSeeds` | vector of ints | Simulator | Lists random seeds to pass to Geant4
`preInitCommands` | vector of strings | Simulator | Geant4 commands to run before the run is initialized
`postInitCommands` | vector of strings | Simulator | Geant4 commands to run after the run is initialized

### Biasing

Biasing is helpful for efficiently simulating the detector's response to various events.
The biasing parameters are given directly to the simulation and are listed below.

Parameter | Type | Accessed By | Description
--- | --- | --- | ---
`biasing.enabled` | bool | DetectorConstruction and RunManager | Should we bias?
`biasing.process` | string | DetectorConstruction | Geant4 process to bias
`biasing.volume` | string | DetectorConstruction | Geant4 volume to bias inside of
`biasing.particle` | string | DetectorConstruction and RunManager | Geant4 particle to bias
`biasing.all` | bool | DetectorConstruction | Should Geant4 bias all particles of the input type?
`biasing.incident` | bool | DetectorConstruction | Should Geant4 bias only the incident particle of the input type?
`biasing.disableEMBiasing` | bool | DetectorConstruction | Should Geant4 disable down-biasing EM?
`biasing.threshold` | double | DetectorConstruction | Minium energy threshold to bias (MeV)
`biasing.factor` | int | DetectorConstruction | Factor to multiply cross-section by

UserActions
---

Because of the wide variety and flexibility of Geant4's UserActions, we have implemented a way for these various classes to all be passed along with their parameters.
This method is extremely similar to how you create Event Processors and give them parameters.
The best way to illustrate how to use one is with an example:
```python
# First create the UserAction using the simcfg module
from LDMX.SimApplication import simcfg
target_brem_filter = simcfg.UserAction("targetBrem", "ldmx::TargetBremFilter")
# Set the parameters that the UserAction uses
target_brem_filter.parameters['volume'] = 'target_PV' # volume to look inside of
target_brem_filter.parameters['recoilEnergyThreshold'] = 1500. #MeV - maximum recoil electron energy
target_brem_filter.parameters['bremEnergyThreshold'] = 2500. #MeV - minimum brem energy
# Then give the UserAction to the simulation so that it knows to use it
simulation.parameters['actions'].append( target_brem_filter )
```

The details of how each UserAction works and what parameters are used are (read: should be) documented within each of those classes. Hopefully, we will get around to documenting the UserActions and how to use them.

Parameter | Type | Accessed By | Description
--- | --- | --- | ---
`actions` | vector of UserActions | RunManager | UserActions to plug into simulation

Generators
---

Parameter | Type | Accessed By | Description
--- | --- | --- | ---
`beamSpotSmear` | vector of doubles | PrimaryGeneratorAction | Define how much to smear the primary vertex in each of the Cartesian directions (x,y,z)
`generators` | vector of strings | PrimaryGeneratorManager | List the primary generators to use in this simulation run

The generator options are: `gun`, `lhe`, `root`, `gps`, `multi`, and `stdhep`.
The generator name you provide to the simulation as a parameter needs to match one of these options _exactly_. Each generator has its own set of parameters.

Several of these generators can be used at once, although not all combinations have been tested.

#### gun

This generator is the basic Geant4 particle gun. It can shoot one particle of a definite position and momentum into the simulation.

Parameter | Type | Accessed By | Description
--- | --- | --- | ---
`gun.particle` | string | ParticleGun | Geant4 name of particle to use
`gun.energy` | double | ParticleGun | Energy of primary particle (GeV)
`gun.position` | vector of doubles | ParticleGun | Location to shoot particle from (mm)
`gun.time` | double | ParticleGun | Time at which to shoot particle (ns)
`gun.direction` | vector of doubles | ParticleGun | Direction to shoot particle (unit-less)

#### lhe

This generator copies the primary vertex from an LHE file into our simulation framework.

Parameter | Type | AccessedBy | Description
--- | --- | --- | ---
`lheFilePath` | string | PrimaryGeneratorManager | Full path to LHE file with primary vertices

#### root

This generator uses a previously generated simulation file to re-do the simulation. It has two modes that control how the previously generated data is used.

Parameter | Type | AccessedBy | Description
--- | --- | --- | ---
`rootPrimaryGenUseSeed` | int | RunManager | Should the simulation use a new seed or use the seed stored in the root file?
`rootResimPath` | string | PrimaryGeneratorManager | Full path to `.root` file to simulate over
`rootPrimaryGenRunMode` | int | PrimaryGeneratorManager | Mode of interpretation

#### gps

_Note: untested._

This generator is the "General Particle Source". It is implemented in Geant4, and has too many parameters to copy over into our framework. The gps can be configured by passing commands for it directly to Geant4 using `postInitCommands`.

#### multi

This generator is the Multi-particle gun. It can generate multiple copies of the same primary particle with the same kinematics. The number of primaries it generates can also be Poisson distributed.

Parameter | Type | AccessedBy | Description
--- | --- | --- | ---
`mpg.nParticles` | int | PrimaryGeneratorManager | number of particles to create (or the mean of the Poisson distribution)
`mpg.enablePoisson` | bool | PrimaryGeneratorManager | Should the number of particles be Poisson distributed?
`mpg.pdgID` | int | PrimaryGeneratorManager | PDG ID of the particle(s) to be the primary
`mpg.vertex` | vector of doubles | PrimaryGeneratorManager | location of primary vertex to shoot the particle(s) from (mm)
`mpg.p` | vector of doubles | PrimaryGeneratorManager | 3-momentum of primary particle(s) (MeV)

#### stdhep

_Not implemented._
