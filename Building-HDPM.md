This describes how one can build the hdpm executable itself. These instructions are based on my own experience in building hdpm and not from the original author.

HDPM is written using the [**_go_** programming language](https://golang.org/) so in order to compile it, one needs **_go_** to be installed. You can download the installation package for your OS from the [**_go_** downloads page](https://golang.org/dl/). I did this on Mac OS X using the package installer, but the steps below should work for any OS once **_go_** is installed. Just make sure it is in your PATH. (For Mac OS X this means adding _/usr/local/go/bin_ to your PATH .)

HDPM requires a few prerequisites in the form of **_go_** packages be installed. The system will install these to a directory tree pointed to by your GOPATH environment variable. If this is not set, then it defaults to _~/go_ . I set mine to a working directory on my laptop, but this is just personal preference.

For hdpm 0.7.2 the four prerequisite packages can be installed with:

* `go get github.com/cpuguy83/go-md2man`
* `go get github.com/spf13/cobra`
* `go get github.com/spf13/pflag`
* `go get gopkg.in/yaml.v2` 

These can also be installed all at once with a single _go get_ command.
Similarly, you can install the **_hdpm_** source itself with:

* `go get github.com/JeffersonLab/hdpm`

It is important that the _hdpm_ source be in the directory tree pointed to by GOPATH. Specifically, it needs to be in _$GOPATH/src/github.com/JeffersonLab/hdpm_ since it will look for the _hdpm/cmd_ directory using GOPATH.

To build the executable, use the **_go_** program itself:

* `cd $GOPATH/src/github.com/JeffersonLab/hdpm`
* `go build -o hdpm main.go`

This can now be placed in some directory that is in your PATH so you can use it. The other source can be discarded if you like since everything is now contained in the _hdpm_ executable binary.
