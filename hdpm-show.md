## hdpm show

Show the current package settings

### Synopsis


Show the current package settings.

The package names and versions are printed by default.

fields: version, url, path, cmds, deps, isPrebuilt, dependents

```
hdpm show [FIELD]
```

### Examples

```
1. hdpm show
2. hdpm show url
3. hdpm show cmds
4. hdpm show dependents
5. hdpm show -p
```

### Options

```
  -e, --extras    Show extra package settings
  -m, --master    Show master package settings
  -p, --prereqs   Show GlueX offline software prerequisites
```

### SEE ALSO
* [hdpm](https://github.com/JeffersonLab/hdpm/wiki/hdpm)	 - A tool for managing GlueX offline software and dependencies

