## hdpm add

Add packages to the current settings

### Synopsis


Add packages to the current package settings.

Restore one or more packages to the default settings.

To see available packages use:
1. hdpm show -e   (for extra packages)
2. hdpm show -m   (for default/master packages)

```
hdpm add PACKAGE...
```

### Examples

```
1. hdpm add hd_utilities
2. hdpm add cmake gluex_workshops
3. hdpm add sim-recon   (to restore default settings)
```

### SEE ALSO
* [hdpm](https://github.com/JeffersonLab/hdpm/wiki/hdpm)	 - A tool for managing GlueX offline software and dependencies

