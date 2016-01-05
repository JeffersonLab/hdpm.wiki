# hdpm - Hall D Package Manager
This is a tool for managing **top-level builds** of the Jefferson Lab Hall-D offline software and online monitoring plugins; Specify a list of paths to the software and its dependencies, and it will set the Hall-D environment variables before building each package, using the standard SCons or Make-based build of each package. Additional commands are provided for top-level downloads, updates, and clean builds. Packages can be built individually or all in turn, with dependency builds being triggered when needed.

## Listed packages
`xerces-c`, `cernlib`, `root`, `amptools`, `geant4`, `evio`, `ccdb`, `jana`, `hdds`, `sim-recon`

## Essential Pages
- [Installing prerequisites](https://github.com/JeffersonLab/hdpm/wiki/Installing-Prerequisites)
- [Getting started](https://github.com/JeffersonLab/hdpm/wiki/Use-Cases)
- [Build configuration](https://github.com/JeffersonLab/hdpm/wiki/Build-Configuration)
- [User interface](https://github.com/JeffersonLab/hdpm/wiki/User-Interface)
- [hdpm at JLab](https://github.com/JeffersonLab/hdpm/wiki/Working-on-JLab-CUE-Machines)