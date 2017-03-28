## hdpm fetch

Fetch packages

### Synopsis


Fetch packages.

Download and unpack packages into the $GLUEX_TOP directory.

```
hdpm fetch [PACKAGE...]
```

### Examples

```
1. hdpm fetch sim-recon --deps
2. hdpm fetch root geant4
3. hdpm fetch --all
4. hdpm fetch sim-recon -d --xml https://halldweb.jlab.org/dist/version.xml
```

### Options

```
  -a, --all          Fetch all packages in the package settings
  -d, --deps         Include dependencies
  -f, --force        Do not skip cernlib on macOS
      --xml string   Version XMLfile URL or path
```

### SEE ALSO
* [hdpm](https://github.com/JeffersonLab/hdpm/wiki/hdpm)	 - A tool for managing GlueX offline software and dependencies

