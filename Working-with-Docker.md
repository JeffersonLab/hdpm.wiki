# Working with Docker
`hdpm` uses [Docker](https://www.docker.com/what-docker) as a tool for packaging Linux binaries for CentOS 6/7, Ubuntu 14, and Fedora 22, with sim-recon and its dependencies being built inside a Docker container, starting with a particular base image, and their binaries being extracted into a tarfile. The Dockerfiles and scripts for carrying this out are located in the "docker" directory. The images resulting from these builds are publicly available at either the [Docker Hub](https://docs.docker.com/docker-hub/) or [Quay](https://quay.io). At Docker Hub, there is one repository for dependencies and another for an automated build of sim-recon. At Quay, there is just a single repository of sim-recon's dependencies for different Linux-distribution tags. 
## Installing Docker
Follow the instructions for your operating system at https://docs.docker.com/engine/installation/.
## Pulling images from repositories
1. `docker pull quay.io/nathansparks/sim-recon-deps:<tag>`
 - tags: `centos6` and `centos7`
2. `docker pull nathansparks/sim-recon-deps:<tag>`
 - tags: `ubuntu14` and `fedora22`
3. `docker pull nathansparks/sim-recon:centos6`

## Development
Docker can also be used to develop sim-recon. The first step is to setup a directory with the source code to be developed and a Dockerfile (for building):
- `cd <path_to_hdpm>/docker/buildfiles && mkdir dev && cd dev`
-  `git clone https://github.com/JeffersonLab/sim-recon`
-  `cp -p ../centos7/Dockerfile .`