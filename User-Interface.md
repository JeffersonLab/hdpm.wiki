# User interface

* **hdpm**
   - Unified interface for managing packages.
   - **usage:** `hdpm <command> [<args>]`
   - **cmds:** `help`, `select`, `save`, `show`, `fetch`, `build`, `update`, `clean`, `install`, `env`, `run`
* **hdpm help**
    - Display available commands or arguments for a particular command.
    - **usage:** `hdpm help [<command>]`
* **hdpm select**
   - Select the settings template specified by the identifier **id** for your next build. If no argument is given, the **master** settings will be selected.
   - **usage:** `hdpm select [<settings-id>]`
   - **usage:** `hdpm select --xml <xmlfile-url> | <xmlfile-path>`
* **hdpm save**
    - Save the current build settings for future builds.
    - **usage:** `hdpm save <settings-id>`
* **hdpm show**
   - Show the current build settings. An optional argument specifies which field of settings to show (**version**, **url**, **path**, **deps**, or **cmds**). Using no arguments will just show the versions.
   - **usage:** `hdpm show [<field-name>]`
* **hdpm fetch**
   - Checkout/clone SVN and Git packages; Download others using **curl**.
   - **usage:** `hdpm fetch [<pkg>...]`
   - **usage:** `hdpm fetch --xml <xmlfile-url> | <xmlfile-path>`
* **hdpm build**
   - Build all selected packages (fetch them if needed). All packages will be built if no arguments are given. There are also options for building packages according to specifications contained in a version XML file, or a list of package(s) passed as argument(s). Dependencies will be built if not already available. If a package has already been built, this command will display information about the build including how long it took to build, disk use, and the timestamp of when it finished.
   - **usage:** `hdpm build [<pkg>...]`
   - **usage:** `hdpm build <dir>`
   - **usage:** `hdpm build --xml <xmlfile-url> | <xmlfile-path>`
* **hdpm update**
   - Update SVN and Git packages. For Git packages not set to *latest* (*master* branch), this will checkout and switch to a local branch denoted by the version.
   - **usage:** `hdpm update [<pkg>...]`
* **hdpm clean**
   - Completely remove build products of selected packages. Only the  *ccdb*, *jana*, *hdds*, and *sim-recon* packages are currently supported.
   - **usage:** `hdpm clean [<pkg>...]`
* **hdpm env**
   - Show the GlueX environment variables.
   - **usage:** `hdpm env [<var>]`
* **hdpm run**
   - Run a command in the GlueX offline environment.
   - **usage:** `hdpm run [<cmd>]`
* **hdpm install**
   - Download a binary distribution of sim-recon and its dependencies, unpack it into the **[top]/.dist** directory, and link each package into the **[top]** directory. The available distribution files can be browsed at https://halldweb.jlab.org/dist. The file corresponding to the latest available commit will be fetched if no argument is given.
   - **usage:** `hdpm install [<commit>]`
   - **usage:** `hdpm install [<tarfile-url> | <tarfile-path>]`
   - List available binary distribution tarfiles.
   - **usage:** `hdpm install -l`