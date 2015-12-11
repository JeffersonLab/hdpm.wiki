# Package manager setup
The [Julia programming language](https://github.com/JuliaLang/julia) is needed to run the package management scripts. A setup script is provided which will put the 64-bit Linux group installation of Julia into your PATH on the JLab CUE. This setup script will download [Julia binaries](http://julialang.org/downloads) for you and set your PATH if the group installation is not available, and it also makes an alias named `hdpm`, which is used as a command to control the various package management scripts.
 - `source setup.(c)sh` (64-bit Linux download/setup)
 - `source setup-osx.(c)sh` (Mac OS X download/setup)
