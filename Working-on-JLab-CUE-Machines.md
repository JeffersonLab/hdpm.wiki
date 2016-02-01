# Using precompiled software
## Quick start 
Build `sim-recon` according to the predefined template named `jlab-dev`.
```
hdpm build jlab-dev
```
## Generating/using a custom build template
The `hdpm v-xml` command is used to replace the versions specified by the current build settings with the versions contained in a version XML file, and facilitates generating new build templates from the **"master"** template. Those working at JLab will want to make a special template called **"jlab"** as a base template for building against the Hall-D group installations (/group/halld/Software/builds). To configure and carry out hdds/sim-recon builds against these preinstalled packages, follow these steps:
- Overwrite the current settings with the master template.
 - `hdpm select master`
- Change the package versions to those from a version XML file.
 - `hdpm v-xml` for [default file](https://halldweb.jlab.org/dist/version.xml)
 - `hdpm v-xml (<xmlfile-url> or <xmlfile-path>)` for other files
- Create the base JLab template with all builds disabled and package paths set to group installations.
 - `hdpm save jlab`
- Enable building **hdds** and **sim-recon** by uncommenting the appropriate lines in "settings/commands.txt".
- To use the master branches of these packages, change their version numbers in "settings/versions.txt" to **latest**.
- Save/write the new settings.
 - `hdpm save <template-id>`
- Build the enabled packages.
 - `hdpm build sim-recon`

All of these steps except the last one are build-configuration steps; They only need to be repeated when changing/updating the preinstalled package versions. 

# Download-limitations due to firewall
Almost all external HTTP traffic is blocked on JLab iFarm machines, preventing one from directly downloading most packages which are hosted externally. These packages include **xerces-c**, **cernlib**, **root**, **amptools**, and **geant4**. Git HTTP traffic is **not** blocked on the iFarm; Clone JLab GitHub repos by running `git clone https://github.com/JeffersonLab/[name]`. In practice these limitations are not very constraining since group installations of almost all of these packages are available, and it usually makes more sense to use these instead. If absolutely necessary one can, for example, download the package(s) to their scratch folder using another machine at JLab not behind the HTTP firewall, such as jlabl3 or jlabl4, and then move it to the desired build directory.