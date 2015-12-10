# Package manager setup
The Julia programming language is needed to run the package management scripts. If working on a 64-bit Linux machine on the JLab CUE (such as iFarm65), one can simply use the group copy of the Julia binary. Otherwise, you will need to download the Julia binary or build it from source. It is recommended to download the binary instead of building it from source, since it takes a very long time to build its LLVM dependencies.

## Quick start options on the JLab CUE
A setup script is provided which will put the 64-bit Linux group installation of Julia into your PATH on the JLab CUE. This script also makes an alias named `hdpm`, which is used as a command to control the various package management scripts.
 - `source setup.(c)sh`

## Download options
1. [Julia binaries](http://julialang.org/downloads)
   - `source setup.(c)sh` (64-bit Linux download/setup)
   - `source setup-osx.(c)sh` (Mac OS X download/setup)
2. [Julia source at GitHub](https://github.com/JuliaLang/julia)