# Prerequisites

You will need the following build tools available in your environment before beginning the installation.

### Linux

The software has been built and tested on CentOS7 and RHEL6.  Using an older Linux releases such as RHEL6 or SLC6 will require you to install and use a more up to date compiler than the default system one. Mac iOS users have been able to compile ldmx-sw as well.

### git

You are seeing this on GitHub, but make sure your computer has `git` installed. On Ubuntu:
```bash
sudo apt install git
```

### CMake

You should have at least CMake 3.0 installed on your machine, and preferably a current version from the [CMake website](https://cmake.org).  As of this writing, the current CMake version is the 3.6.2 release.  The installation will not work with any 2.x version of cmake, which is too old. On Ubuntu, the version of cmake in the repositories is new enough:
```
sudo apt install cmake && sudo apt upgrade
```

### GCC

You will need a version of GCC that supports the C++-17 standard. GCC version 7.0 is the first version that supports this standard, but a lot of ldmx-sw has been developed using GCC 8.2.

## External Packages

You will first need to install or have available at your site a number of external dependencies before building the actual framework.

### Boost
The [boost](https://www.boost.org/) libraries for C++ give additional and well tested C++ tools that ldmx-sw uses occasionally instead of re-inventing the wheel. On Ubuntu, it is simple enough to install:
```bash
sudo apt install libboost-all-dev
```
_Note_: This package depends on (and therefore installs) the python 3.6 library. ldmx-sw depends on some functionality from python 2.7, so you will have to either remove the python 3.6 library or point ldmx-sw to python 2.7 specifically in the cmake command below.

### Xerces

The [Xerces C++](http://xerces.apache.org/xerces-c/download.cgi) framework is required for GDML support in Geant4 so it must be installed first.

You can install it from scratch using a series of commands such as the following:

``` bash
wget http://apache.mirrors.hoobly.com//xerces/c/3/sources/xerces-c-3.2.2.tar.gz
tar -zxvf xerces-c-3.2.0.tar.gz
cd xerces-c-3.2.0
mkdir install
cmake -DCMAKE_INSTALL_PREFIX=$PWD/install
cmake --build . --target install
cd install
export XercesC_DIR=$PWD
```
Note that the `install` directory can technically be anywhere you wish. If you want to install xerces-c to `/usr/local/` and you have sudo access, you can.

The *XercesC_DIR* environment variable is optional and for convenience.  Where you see these types of variables in these instructions, you may also substitute the actual full path to your local installation of that dependency.

### Geant4

You need to have a local Geant4 installation available with GDML enabled.  You can check for this by looking for the header files in the Geant4 include dir, e.g. by doing `ls G4GDML*.hh` from that directory.  If no files are found, then it is not enabled in your installation.

LDMX uses a custom version of Geant4 10.02.p03 that includes modifications to the range in which the Bertini Cascade model is used and fixes to the calculation of the Gamma to mu+mu- matrix element.  This version of geant4 can be cloned from github as follows: 

``` bash
git clone -b LDMX.10.2.3_v0.3 --single-branch https://github.com/LDMXAnalysis/geant4.git 
cd geant4
```

Geant4 is then built by issuing the following commands:

``` bash
mkdir build; cd build
cmake -DGEANT4_USE_GDML=ON -DGEANT4_INSTALL_DATA=ON -DXERCESC_ROOT_DIR=$XercesC_DIR \
    -DGEANT4_USE_OPENGL_X11=ON -DCMAKE_INSTALL_PREFIX=../install ..
cmake --build . --target install
cd ../install
export G4DIR=$PWD
```

If you get errors about Xerces not being found, then check that the path you provided is correct and that the directory contains a lib dir with the Xerces so (shared library) files.

Installing on Ubuntu laptops (us: Linux Mint) can require a couple of dependencies to fix the errors: EXPAT error, Could not find X11, Could not find X11 headers, Could not find OpenGL. Add `-DGEANT4_USE_SYSTEM_EXPAT=OFF'` to the CMake argument, before the last `..`, and install these dependencies before the CMake step:

``` bash
sudo apt install libx11-dev libxmu-dev libgl1-mesa-dev
```

After it is installed, you can source `geant4.sh` in the `bin` directory. This script defines the environment variable `G4DIR` which points to the installation.

### ROOT

LDMX is standardizing on ROOT 6, and no support for ROOT 5 is planned.

ROOT has many installation options and optional dependencies, and the [building ROOT documentation](https://root.cern.ch/building-root) covers this in full detail.

Some prerequisites under Ubuntu (if not sufficient, see Prerequisites page on ROOT website):
```bash
sudo apt install libxpm-dev libxft-dev libxext-dev libgl-dev libglu-dev libgsl-dev libpython2.7-dev
```

These commands should install a current version of ROOT locally:

``` bash
wget https://root.cern.ch/download/root_v6.16.00.source.tar.gz
tar -zxvf root_v6.16.00.source.tar.gz
mkdir root-6.16.00-build
cd root-6.16.00-build
cmake -DCMAKE_INSTALL_PREFIX=../root-6.16.00-install -Dgdml=ON -Dgnuinstall=ON -Dcxx17=ON ../root-6.16.00
cmake --build . --target install
```

Depending on what extra tools you want to use in ROOT, you should supply your own extra CMake arguments to enable them. When you source `thisroot.sh`, it defines the bash environment variable `ROOTSYS` to be the locations of the install.

### xgboost

The `xgboost` library is used by the `EcalVetoProcessor` to run the boosted decision tree (BDT).
If you don't need to run the ECal veto, this dependency is optional.
The easiest way to install `xgboost` is to use `pip`:
```bash
pip install xgboost
```
Other methods can be found on [xgboost's documentation](https://xgboost.readthedocs.io/en/latest/build.html).

# Building ldmx-sw

Now that Geant4 and ROOT are installed with GDML support, you should be able to compile the LDMX software framework. We have finally made it!

First, you need to download the `ldmx-sw` repository and make a build directory.
```bash
git clone https://github.com/LDMX-Software/ldmx-sw.git
cd ldmx-sw
mkdir build; cd build;
```

You need to tell `ldmx-sw` where its dependencies are. There are a few ways to do this. The simpler way is to `source` various setup scripts of the dependencies:
```bash
source <path-to-root-install>/bin/thisroot.sh
source <path-to-geant4-install>/bin/geant4.sh
```

But not all of our dependencies have a setup script, so you do need to provide some parameters to `cmake`. If you don't want to run these setup scripts (for whatever reason), you can provide more `cmake` parameters to define where these dependencies are. Here is an example `cmake` command. The `cmake` command needs to be run from within the build directory and it may change depending on what your specific building environment is.
```bash
cmake -DCMAKE_INSTALL_PREFIX=../install -DXercesC_DIR=<path-to-xerces-c-install> ../
```
For a customization example, if your computer has a python3 version installed, you will need to use the custom python parameters in cmake. These parameters go before the final `../` in the `cmake` command above.
```bash
-DPYTHON_EXECUTABLE=`which python` -DPYTHON_INCLUDE_DIR=${PYTHONHOME}/include/python2.7 -DPYTHON_LIBRARY=${PYTHONHOME}/lib/libpython2.7.so
```

After the `cmake` step exits without any errors, you can build and install `ldmx-sw` with the following command
```bash
cmake --build . --target install
```
Now you have an installation of *ldmx-sw* in the *ldmx-sw-install* directory.

## Setting Up the Environment 

The build will generate a script for setting up the shell environment that is necessary to run the binaries.  The script is automatically copied to the `bin` directory of your installation directory when running `make install`.

Now you need to tell your computer where the _ldmx-sw_ install is. This can be done by running the following lines (it might make things easier if you put these lines in your `.bash_profile` so that they are automatically run when you open a new terminal).

``` bash
export LDMX_INSTALL_PREFIX=/full/path/to/ldmx/install
source <path-to-root-install>/bin/thisroot.sh
source <path-to-geant4-install>/bin/geant4.sh
export LD_LIBRARY_PATH=$LDMX_INSTALL_PREFIX/lib:$LD_LIBRARY_PATH
export PATH=$LDMX_INSTALL_PREFIX/bin:$PATH
export PYTHONPATH=$LDMX_INSTALL_PREFIX/lib/python:$PYTHONPATH
```
Once you have executed the above command in your shell, you should be able to execute programs like `ldmx-app` without any additional setup.

## Next Steps

Now that you have an installation of ldmx-sw, you can start writing your own processors to start studying physics! Fork the [kickstart repository](https://github.com/LDMX-Software/ldmx-analysis) and you can start writing your own processors in there. You can also check out some [Startup Excercises](https://github.com/LDMX-Software/ldmx-sw/wiki/Startup-Exercises) (practice makes perfect!).

## Help

Comments, suggestions or cries for help can be sent to [Omar Moreno](mailto:omoreno@slac.stanford.edu) or posted in the #getting_started channel of the [LDMX Software Slack](https://ldmxsoftware.slack.com/).  

## References

* [LDMX-SW Doxygen Documentation](https://ldmxanalysis.github.io/ldmx-sw/html/index.html)
