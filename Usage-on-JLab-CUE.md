# Using group builds on JLab CUE
## Development build
To build `sim-recon` and friends against the latest group builds of dependencies:
```
hdpm select --xml jlab-dev
hdpm install
```
## No-build option
To use the latest group build of sim-recon:
```
hdpm select --xml jlab
hdpm env -w
source $GLUEX_TOP/.hdpm/env/master.[c]sh
```
