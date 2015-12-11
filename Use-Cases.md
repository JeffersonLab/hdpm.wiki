# Use cases
The following instructions assume a user on a `Linux` platform, working in a `tcsh` shell. The hdpm setup script must be run from the `hdpm` directory before use.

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
- `hdpm fetch-dist` (install latest software, rerun to update)

## Installing from source code
- If wanted, edit the configuration text files in the "settings" directory.
- `hdpm build` (build sim-recon after building its requirements, rerun to see build info.)

## Setting the runtime environment variables
- `source <path_to_hdpm>/pkgs/env-setup/hdenv.csh`
- `source <path_to_hdpm>/pkgs/.dist/env-setup/hdenv.csh` for binary distribution