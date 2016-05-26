# User interface
Julia scripts (located in the **"src"** directory) are used to prepare, manage, and execute top-level builds. For typical usage, the user should not need to modify these. The scripts are controlled through the `hdpm` command line interface.

* **hdpm**
   - Unified interface for managing packages.
   - **usage:** `hdpm <command> [<args>]`
   - **cmds:** `help`, `select`, `save`, `show`, `fetch`, `build`, `update`, `clean`, `clean-build`, `v-xml`, `install`
* **hdpm help**
    - Display available commands or arguments for a particular command.
    - **usage:** `hdpm help [<command>]`
* **hdpm select**
   - Select the settings template specified by the identifier **id** for your next build; all scripts will use the settings which have been copied from the templates directory by running this command. If no argument is given, the **master** template will be selected.
   - **usage:** `hdpm select [<template-id>]`
* **hdpm save**
    - Save the current build settings as a new template for future builds.
    - **usage:** `hdpm save <template-id>`
* **hdpm show**
   - Show the current build settings. 2 optional arguments specify which column of settings to show (**"version"**, **"url"**, **"path"**,**"deps"**, or **"cmds"**) and/or the integer number of spaces between columns. Use no arguments to show both the version and path settings with the default spacing (2 spaces).
   - **usage:** `hdpm show [<column-name>] [<column-spacing>]`
* **hdpm fetch**
   - Checkout/clone SVN and Git packages; Download others using **curl**.
   - **usage:** `hdpm fetch [<pkg>...]`
* **hdpm build**
   - Build all selected packages (fetch them if needed). All packages will be built if no arguments are given. There are also options for building packages according to specifications contained in a build template, version XML file, or a list of package(s) passed as argument(s). Dependencies will be built if not already available. If a package has already been built, this command will display information about the build including how long it took to build, disk use, and the timestamp of when it finished.
   - **usage:** `hdpm build [<pkg>...]`
   - **usage:** `hdpm build [<template-id>]`
   - **usage:** `hdpm build [<xmlfile-url> | <xmlfile-path>]`
* **hdpm update**
   - Update SVN and Git packages. For Git packages not set to *latest* (*master* branch), this will checkout and switch to a local branch denoted by the version.
   - **usage:** `hdpm update [<pkg>...]`
* **hdpm clean**
   - Completely remove build products of selected packages. Only the  *ccdb*, *jana*, *hdds*, and *sim-recon* packages are currently supported.
   - **usage:** `hdpm clean [<pkg>...]`
* **hdpm clean-build**
   - Do a clean build of the packages. This is normally used after running `hdpm update`. It will first delete your old executables, includes, and shared libs before building. This is currently supported for the *ccdb*, *jana*, *hdds*, and *sim-recon* packages.
   - **usage:** `hdpm clean-build [<pkg>...]`
* **hdpm v-xml**
   - Replace the current versions with versions from a version XML file. If no argument is given https://halldweb.jlab.org/dist/version.xml will be used.
   - **usage:** `hdpm v-xml [<xmlfile-url> | <xmlfile-path>]`
* **hdpm install**
   - Download a binary distribution of sim-recon and its dependencies, unpack it into the **"[top]/.dist"** directory, and link each package into the **"[top]"** directory. The available distribution files can be browsed at https://halldweb.jlab.org/dist. The file corresponding to the latest available commit will be fetched if no argument is given.
   - **usage:** `hdpm install [<commit>]`
   - **usage:** `hdpm install [<tarfile-url> | <tarfile-path>]`
   - List available binary distribution tarfiles.
   - **usage:** `hdpm install -l`