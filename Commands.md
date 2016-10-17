# Commands

* **hdpm**
   - Root command.
   - **usage:** `hdpm <command> [<args>]`
   - **cmds:** `help`, `select`, `save`, `show`, `fetch`, `build`, `update`, `clean`, `install`, `env`, `run`
* **hdpm help**
    - Display available commands or arguments for a particular command.
    - **usage:** `hdpm help [<command>]`
* **hdpm select**
   - Select the package settings specified by the **settings id**. If no argument is given, the **master** (default) settings will be selected.
   - **usage:** `hdpm select [<settings-id>]`
   - **usage:** `hdpm select --xml <xmlfile-url> | <xmlfile-path>`
* **hdpm save**
    - Save the current package settings for later use (to $GLUEX_TOP/.saved-settings/**id**).
    - **usage:** `hdpm save <settings-id>`
* **hdpm show**
   - Show the current package settings. An optional argument specifies which field of settings to show (**version**, **url**, **path**, **deps**, **cmds**, or **isPrebuilt**). Using no arguments will show the versions.
   - **usage:** `hdpm show [<field-name>]`
   - Show GlueX offline software prerequisites.
   - **usage:** `hdpm show --prereqs`
* **hdpm fetch**
   - Fetch packages and dependencies.
   - **usage:** `hdpm fetch [<pkg>...]`
   - **usage:** `hdpm fetch --xml <xmlfile-url> | <xmlfile-path>`
* **hdpm build**
   - Build all selected packages (fetch them if needed). All packages will be built if no arguments are given. There are also options for building packages according to a specification contained in a version XML file, or a list of package(s) passed as argument(s). Dependencies will be built if not already available. If a package has already been built, this command will display information about the build, including the duration of the build, disk use, and the timestamp of when it finished.
   - **usage:** `hdpm build [<pkg>...]`
   - **usage:** `hdpm build <dir>`
   - **usage:** `hdpm build --xml <xmlfile-url> | <xmlfile-path>`
* **hdpm update**
   - Update SVN and Git repositories.
   - **usage:** `hdpm update [<pkg>...]`
* **hdpm clean**
   - Completely remove build products of selected packages. Only the **ccdb**, **jana**, **hdds**, **gluex_root_analysis**, and **sim-recon** packages are currently supported.
   - **usage:** `hdpm clean [<pkg>...]`
* **hdpm env**
   - Print/write the GlueX environment variables (to $GLUEX_TOP/env-setup/**id**.[c]sh).
   - **usage:** `hdpm env [<var>]`
* **hdpm run**
   - Run a command in the GlueX offline environment.
   - **usage:** `hdpm run [<cmd>]`
* **hdpm install**
   - Download a binary distribution of sim-recon and its dependencies, unpack it into the $GLUEX_TOP/.dist directory, and link each package into the $GLUEX_TOP directory. The available distribution files can be browsed at https://halldweb.jlab.org/dist. The file corresponding to the latest available commit will be fetched if no argument is given.
   - **usage:** `hdpm install [<commit>]`
   - **usage:** `hdpm install [<tarfile-url> | <tarfile-path>]`
   - List available binary distribution tarfiles.
   - **usage:** `hdpm install -l`