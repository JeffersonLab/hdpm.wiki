# Use cases
The following instructions assume a user on a `Linux` platform, working in a `tcsh` shell. The hdpm [setup script](https://github.com/JeffersonLab/hdpm/wiki/Package-Manager-Setup) must be run from the `hdpm` directory before use.

## Starting from scratch
- `git clone https://github.com/JeffersonLab/hdpm`
- `cd hdpm`
- `source setup.csh`

## Updating hdpm repository
- `git pull`
- `source setup.csh`

## Getting help with hdpm commands
- `hdpm` to show available commands
- `hdpm help <command>` to see usage

## Installing pre-compiled software
- `hdpm fetch-dist` to install latest software; Rerun this command to update

## Installing from source code
- To modify the build configuration, edit the text files in the "settings" directory
- `hdpm build sim-recon` to build sim-recon after building its requirements
- Rerun the previous command to see build info.
- `hdpm update sim-recon` to update code, and/or edit sim-recon source code manually
- `hdpm clean-build sim-recon` to delete previous build products before rebuilding

## Building sim-recon against pre-compiled dependencies
The quickest way to get started is to utilize the predefined template named `home-dev` to direct your build.
```
hdpm build home-dev
```
To generate/use a custom build template, follow these steps:
- `hdpm fetch-dist` to fetch/update pre-compiled software
- `hdpm select master` to overwrite current settings with master template
- `hdpm save dist` to generate a base template configured with the pre-compiled software
- Uncomment the hdds/sim-recon lines in the "settings/commands.txt" file
- `hdpm save <template-id>` to save the new settings
- `hdpm build sim-recon`

## Setting the runtime environment variables
- `source <path_to_hdpm>/pkgs/env-setup/hdenv.csh`
- `source <path_to_hdpm>/pkgs/.dist/env-setup/hdenv.csh` for binary distribution