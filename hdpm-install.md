## hdpm install

Install packages and dependencies

### Synopsis


Install packages and dependencies.

```
hdpm install [PACKAGE...]
```

### Examples

```
1. hdpm install
2. hdpm install sim-recon
3. hdpm install geant4 amptools xerces-c
4. hdpm install sim-recon --xml https://halldweb.jlab.org/dist/version.xml
5. hdpm install gluex_root_analysis -i
6. hdpm install --dist

Usage:
  hdpm install DIRECTORY
Example:
  hdpm install sim-recon/master/src/plugins/Analysis/pi0omega
```

### Options

```
  -c, --clean          Clean/remove symbolic links
      --dist           Install binary distribution of GlueX software
  -i, --info           Show current build information and exit
  -j, --jobs string    Number of jobs to run in parallel
  -l, --list           List available binary distribution tarfiles
      --no-check-url   Do not check URL
  -t, --tag string     Force selection of a OS tag (binary dist)
      --xml string     Version XMLfile URL or path
```

### SEE ALSO
* [hdpm](https://github.com/JeffersonLab/hdpm/wiki/hdpm)	 - A tool for managing GlueX offline software and dependencies

