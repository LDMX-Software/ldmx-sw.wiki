# Generators

This page documents the various ways one can generate particles in ldmx-sw.  Particle generation and simulation is done via GEANT4 and the executable is `ldmx-sim`.  Job steering can be controlled through macros.  An example job would be:
```
ldmx-sim myexample.mac
```
where `myexample.mac` contains:
```
/persistency/gdml/read detector.gdml
/run/initialize
/gun/particle e-
/gun/energy 4 GeV
/gun/position 0 0 -10 mm
/gun/direction 0.0 0.0 1.0 
/ldmx/persistency/root/file test-input.root
/run/beamOn 100
```

## General settings

## Particle Gun

## LHE input

## ROOT input

## Multiparticle gun
