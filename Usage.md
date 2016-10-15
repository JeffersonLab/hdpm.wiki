# Usage
The following instructions assume a 64-bit Linux user working in a `tcsh` shell.

## hdpm setup
Downloading hdpm is not necessary on the JLab CUE, see next section below.

You can find download links for the latest release at https://github.com/JeffersonLab/hdpm/releases.

64-bit Linux and macOS binary releases are available.

The following commands are for version `0.2.0`, and include a command to download it from the command line.

macOS users should replace `linux` with `macOS` in the following commands.
```
curl -OL https://halldweb.jlab.org/dist/hdpm/hdpm-0.2.0.linux.tar.gz
tar xf hdpm-0.2.0.linux.tar.gz
setenv PATH $PWD/hdpm-0.2.0/bin:$PATH
setenv GLUEX_TOP /path/to/your/package/directory
```
If $GLUEX_TOP is an empty string or unset, hdpm will use the current working directory.

## hdpm setup at JLab
```
setenv PATH /group/halld/Software/hdpm/0.2.0/bin:$PATH
setenv GLUEX_TOP /path/to/your/package/directory
```

## Getting help with hdpm commands
To show available commands:
```
hdpm
```
To see usage:
```
hdpm help <command>
```

## Package configuration
Run "hdpm select" to write the default package settings to the **settings** directory.

To customize the package settings, edit the JSON files in the **settings** directory. 

To save your package settings:
```
hdpm save <settings-id>
```
To select a group of package settings:
```
hdpm select <settings-id>
```
To set your versions using a version XMLfile:
```
hdpm select --xml https://halldweb.jlab.org/dist/version_1.27.xml
```

## Building sim-recon and its dependencies
The following cycle is typical in usage of hdpm. 

First you do an initial build, then you modify or update the source code (repository) of sim-recon, and finally you remove/clean the build products before rebuilding.
```
hdpm build sim-recon
hdpm update sim-recon
hdpm clean sim-recon
hdpm build sim-recon
```

## Installing pre-compiled software
To install the latest prebuilt packages:
```
hdpm install
```
Rerun this command to update.

## Building sim-recon against pre-compiled dependencies
```
hdpm install
hdpm build sim-recon
```

## Setting the Hall-D environment variables
```
source $GLUEX_TOP/env-setup/master.csh
```
To use packages from binary distribution:
```
source $GLUEX_TOP/env-setup/dist.csh
```