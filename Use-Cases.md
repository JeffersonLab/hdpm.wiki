# Use cases
The following instructions assume a user working in a `tcsh` shell. The hdpm [setup script](https://github.com/JeffersonLab/hdpm/wiki/Package-Manager-Setup) must be sourced before running `hdpm` commands.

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
- `hdpm install` to install latest software; Rerun this command to update

## Building sim-recon against pre-compiled dependencies
```
hdpm install
hdpm build sim-recon
```

## Building sim-recon and its dependencies
- To modify the build configuration, edit the text files in the "settings" directory
- `hdpm build sim-recon` to build sim-recon after building its requirements
- Rerun the previous command to see build info.
- `hdpm update sim-recon` to update code, and/or edit sim-recon source code manually
- `hdpm clean-build sim-recon` to delete previous build products before rebuilding

## Setting the Hall-D environment variables
- `source <path_to_hdpm>/pkgs/env-setup/master.csh`
- `source <path_to_hdpm>/pkgs/env-setup/dist.csh` for binary distribution