# Using version XML files
The `hdpm v-xml` command is used to replace the versions specified by the current build settings with the versions contained in a version XML file, and facilitates generating new build templates from the **"master"** template. Those working at JLab will want to make a special template called **"jlab"** as a base template for building against the Hall-D group installations.
- Overwrite the current settings with the master template
 - `hdpm select master`
- Change the package versions to those from a version XML file
 - `hdpm v-xml` for [default file](https://halldweb.jlab.org/dist/version.xml)
 - `hdpm v-xml (<xmlfile-url> or <xmlfile-path>)` for other files
- Create the base JLab template with all builds disabled and package paths set to group installations
 - `hdpm save jlab`
- Enable builds (e.g. for **hdds** and **sim-recon**) by uncommenting the appropriate lines in "settings/commands.txt"
- To use the trunk or master branch of a package, change the version number in "settings/versions.txt" to **latest**
- Save/write the new settings
 - `hdpm save <template-id>`