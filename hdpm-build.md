## hdpm build

Build packages and dependencies

### Synopsis


Build packages and dependencies.

```
hdpm build [PACKAGE...]
```

### Examples

```
1. hdpm build sim-recon
2. hdpm build geant4 amptools xerces-c
3. hdpm build --all
4. hdpm build sim-recon --xml https://halldweb.jlab.org/dist/version.xml
5. hdpm build gluex_root_analysis -i

Usage:
  hdpm build DIRECTORY
Example:
  hdpm build sim-recon/master/src/plugins/Analysis/pi0omega
```

### Options

```
  -a, --all           Build all packages in the package settings
  -i, --info          Show current build information and exit
  -j, --jobs string   Number of jobs to run in parallel
      --xml string    Version XMLfile URL or path
```

### SEE ALSO
* [hdpm](https://github.com/JeffersonLab/hdpm/wiki/hdpm)	 - A tool for managing GlueX offline software and dependencies

