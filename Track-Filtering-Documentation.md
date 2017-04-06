The TrackFilterPlugin is a sim plugin within the `ldmx-sim` application which implements a sub-framework for saving tracks using a flexible system of filters and filter chains.

The following criteria can be applied as filters for track saving:

- KE at track vertex

- PDG code or name of particle

- Creator physics process

- Creator physics process of daughter particles

- Name of detector region

- Name of geometric logical volume

- Track ID

- Saving of all tracks

Aside from the KE threshold and the "save all" filters, each filter may be composed of one or more items, such as multiple PDG codes.  In general, only one of these items needs to match for the filter to return true.

Filters are combined together into filter chains.  All filters in a chain must pass for the processed track to be flagged for saving by the plugin.

Multiple filters may be active, and if any filter chain passes then the track will be flagged for saving.

Filter chains may be activated in the pre or post tracking hooks (post is the default).

There is an extensive set of Geant4 macro commands for creating and configuring the filters and making the filter chains.  (Guidance has been implemented so usage should be fairly self-explanatory.)

```
Idle> ls                                                                      
Command directory path : /ldmx/plugins/TrackFilterPlugin/                     


Guidance :
Commands for the sim plugin TrackFilterPlugin

 Sub-directories : 
 Commands :        
   verbose * Set the verbosity level of the sim plugin (1-4).
   threshold * Set kinetic energy threshold at track vertex  
   pdgid * Filter on PDG ID code                             
   particle * Filter on the name of a particle               
   process * Filter on creator physics process name          
   parent * Filter on creator physics process of daughter tracks
   region * Filter on name of detector region                   
   volume * Filter on name of logical volume at track vertex  
   trackid * Filter on track ID
   pass * Filter that always passes                             
   create * Create a filter chain from the current set of filters
   print * Print out filter chain information                    
   action * Set the tracking action ('pre' or 'post')          
```

The plugin is activated as follows from a Geant4 run macro:

```
/ldmx/plugins/load TrackFilterPlugin
```

Here are a few examples of creating filter chains...

Save all tracks in the event:

```
/ldmx/plugins/TrackFilterPlugin/pass
/ldmx/plugins/TrackFilterPlugin/create SaveAllTracks
```

Save neutrons above 5 MeV KE coming from PN reactions:

```
/ldmx/plugins/TrackFilterPlugin/threshold 5 MeV
/ldmx/plugins/TrackFilterPlugin/pdgid 2112
/ldmx/plugins/TrackFilterPlugin/process photonNuclear true
/ldmx/plugins/TrackFilterPlugin/action pre
/ldmx/plugins/TrackFilterPlugin/create NeutronFilter
```

Save all parents of PN secondaries:

```
/ldmx/plugins/TrackFilterPlugin/parent photonNuclear true
/ldmx/plugins/TrackFilterPlugin/action post
/ldmx/plugins/TrackFilterPlugin/create PNParentFilter
```

Save all tracks originating in the calorimeters:

```
/ldmx/plugins/TrackFilterPlugin/region CalorimeterRegion
/ldmx/plugins/TrackFilterPlugin/action pre
/ldmx/plugins/TrackFilterPlugin/create CalFilter
```

You can list active filter chains using this command:

```
/ldmx/plugins/TrackFilterPlugin/print
```

You can also print out information for a single filter chain by name:

```
/ldmx/plugins/TrackFilterPlugin/print MyFilter
```

By default, tracks are saved outside the calorimeter region, so typically this plugin would be used to save extra information about tracks originating in the ECal or HCal.