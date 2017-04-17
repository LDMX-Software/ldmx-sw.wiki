The `ldmx-app` application is used for reconstruction and analysis of simulation and data from the LDMX experiment.  The application receives its configuration for a given purpose by interpreting a python script which contains instructions about what C++ code to run and what parameters to run.  The python script is _not_ run for each event, but instead is used to determine the configuration of the C++ code which is run for each event.

## Brief summary of running `ldmx-app`

From the commandline, the application is run as follows:

    $ ldmxsw [application arguments] {configuration_script.py} [arguments for configuration script]

The configuration script language is discussed in more detail below.

### Application arguments

Application arguments affect the overall behavior of the `ldmx-app` application.  Currently, none are defined, but they could include controls on the logging output for example.

### Configuration script arguments

Arguments after the `.py` file on the commandline will be passed to the script as normal arguments to the python script.  These can be used in many ways to adjust the behavior of the script.  Some examples are given below in the Tips and Tricks section.

# The Configuration Script

## An example configuration script

## The Process Object

The Process object represents the overall processing step.  It must be included in any `ldmx-app` configuration.  When the Process is constructed, the user must provide a processing pass name.  This processing pass name is used to identify the products in the data file and cannot be repeated when later processing the same file.  The pass name is useful when a file has been processed multiple times -- for example, when reprocessing a file with new calibration constants.  In the example above, the process name is `digi`, so the line which constructs the Process is:

    p=ldmxcfg.Process("digi")

