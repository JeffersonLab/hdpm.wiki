# Using precompiled software
## Development build
To build `sim-recon` against prebuilt installations of dependencies on JLab CUE:
```
hdpm select --xml jlab-dev
hdpm build sim-recon
```
## No build option
To use the latest tagged, prebuilt sim-recon:
```
hdpm select --xml jlab
hdpm env
source $GLUEX_TOP/env-setup/master.[c]sh
```