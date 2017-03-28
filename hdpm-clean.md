## hdpm clean

Clean build products of selected packages

### Synopsis


Clean/remove build products of selected packages.

The following packages are supported:
  ccdb, jana, hdds, sim-recon, hdgeant4, gluex_root_analysis

```
hdpm clean [PACKAGE...]
```

### Examples

```
1. hdpm clean hdds sim-recon
2. hdpm clean --all
3. hdpm clean sim-recon --deps

Usage:
  hdpm clean DIRECTORY
Example:
  hdpm clean sim-recon/master/src/plugins/Analysis/pi0omega
```

### Options

```
  -a, --all          Clean all packages in the package settings
  -d, --deps         Include dependencies
      --obliterate   Clean packages for distribution, obliterate source code!
      --rm           Remove packages not under Git/SVN version control
```

### SEE ALSO
* [hdpm](https://github.com/JeffersonLab/hdpm/wiki/hdpm)	 - A tool for managing GlueX offline software and dependencies

