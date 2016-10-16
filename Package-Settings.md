# Package settings
The **GLUEX_TOP** environment variable is used to set the top-level package directory.
The current working directory will be used if $GLUEX_TOP is an empty string or unset.

Each package can be configured with a JSON file, located in the $GLUEX_TOP/**settings** directory.

To remove a non-core package, delete its settings file.

**Package fields**:

0. **name** : string
    - Name of the package.
    - **important:** Do not change the name of a listed package. The default name is used by hdpm.

1. **version** : string
    - Version, SVN revision, or Git tag/branch of each package. Use this setting to control which version of each package is checked-out/downloaded and built. For SVN and Git packages, set the version to **master** to use the most recent revision of the trunk for SVN or master branch for Git.

2. **url** : string
    - URL of each SVN, Git, or other package. If the URL contains the version number of a package, it can be replaced with **[VER]**.

3. **path** : string
    - Filesystem path of package. If a relative path is given, it will be joined with the $GLUEX_TOP directory before being used. If the path contains the version number and/or **BMS_OSNAME**, they can be replaced by **[VER]** and/or **[OS]**, respectively. 

4. **cmds** : array of strings
    - List of build/configure commands to run for each package, including configuration options and number of threads to use in each build. All of the essential SCons and Make-based builds are supported at this time; However, for **cernlib** just the 2005 version of the Vogt-64-bit build is supported, and cannot be customized. Setting its commands will have no effect.

5. **deps** : array of strings
    - List of dependencies to install first.

6. **isPrebuilt** : boolean
    - Set to true if the package is prebuilt or to disable the build.
   