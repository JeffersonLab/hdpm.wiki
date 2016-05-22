# hdpm - Hall D Package Manager
hdpm is a tool for building Hall-D offline simulation and reconstruction software (aka [sim-recon](https://github.com/JeffersonLab/sim-recon)) and its dependencies. Specify a list of paths to sim-recon and its dependencies, and it will set the Hall-D environment variables before building each package, using the standard SCons or Make-based build system of each package. Additional commands are provided for downloads, updates, and clean builds. Packages can be built individually or all in turn, with dependency builds being triggered when needed. hdpm can also be used to install precompiled packages on Linux and Mac OS X, speeding up the setup of a Hall-D offline software development environment.

## Listed packages
`xerces-c`, `cernlib`, `root`, `amptools`, `geant4`, `evio`, `rcdb`, `ccdb`, `jana`, `hdds`, `sim-recon`, `gluex_root_analysis`, `gluex_workshops`

## Essential Pages
- [Installing prerequisites](https://github.com/JeffersonLab/hdpm/wiki/Installing-Prerequisites)
- [Getting started](https://github.com/JeffersonLab/hdpm/wiki/Use-Cases)
- [Build configuration](https://github.com/JeffersonLab/hdpm/wiki/Build-Configuration)
- [User interface](https://github.com/JeffersonLab/hdpm/wiki/User-Interface)
- [hdpm at JLab](https://github.com/JeffersonLab/hdpm/wiki/Working-on-JLab-CUE-Machines)