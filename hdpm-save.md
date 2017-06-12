## hdpm save

Save the current package settings

### Synopsis


Save the current package settings.

Give a name for the package settings as the only argument.

Saved settings are restored by using the select command:
  hdpm select NAME

```
hdpm save NAME
```

### Examples

```
1. hdpm save test
2. hdpm save root5
3. hdpm save jlab -c "hdgeant4 test"
```

### Options

```
  -c, --comment string   Comment
```

### SEE ALSO
* [hdpm](https://github.com/JeffersonLab/hdpm/wiki/hdpm)	 - A tool for managing GlueX offline software and dependencies

