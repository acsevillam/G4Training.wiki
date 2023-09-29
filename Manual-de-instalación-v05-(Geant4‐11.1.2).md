## 1. Prerequisites

OS recommended: Ubuntu 22.04

To use the most common and useful Geant4 components (in Medical and Detectors Physics), you need install some package on your ubuntu system via terminal using $sudo apt-get install --package-- or synaptic package manager.

- GDML Support
requires: libxerces-c-dev

- User Interface and Visualization
requires: qt4-dev-tools, freeglut3-dev, libmotif-dev, tk-dev

- other requirements: cmake, libxpm-dev, libxmu-dev, libxi-dev

`$ sudo apt-get install libxerces-c-dev qt4-dev-tools freeglut3-dev libmotif-dev tk-dev cmake libxpm-dev libxmu-dev libxi-dev`

## 2. Building from source files

Create a folder "geant4" in your system:

`$ cd /opt/`

`$ sudo mkdir applications`

`$ cd applications`

`$ sudo mkdir geant4`

Download and copy [geant4.10.04](http://geant4.cern.ch/support/source/geant4.10.04.p01.tar.gz) source files to geant4 folder, then unpack it:

`$ sudo mv ~/Downloads/geant4.10.04.p01.tar.gz /opt/applications/geant4/.`

`$ cd /opt/applications/geant4/`

`$ sudo tar -zxvf geant4.10.04.p01.tar.gz`

## 3. Running an example

## 4. References