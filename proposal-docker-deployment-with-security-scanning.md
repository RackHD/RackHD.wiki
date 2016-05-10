# Docker deployment and validation scanning with Clair



## Background

We have received multiple requests to run RackHD as a series of docker containers rather than as a VM based appliance instance. An initial docker/container based deployment was set up in the various projects, but is not yet being tested on a regular basis or validated. This would work make Docker images a core part of the RackHD project deliverables, including testing those images.

## Goals

- Add documentation on conventions and how we build our docker images for RackHD
- Create tests that stand up Docker and run existing integration tests against that instance to validate it
- Investigate Clair (https://github.com/coreos/clair) vulnerability scanning for the RackHD docker images
- Investigate Nautilus (https://blog.docker.com/2016/05/docker-secure-scanning/) vulnerability scanning for the RackHD docker images
- Determine a security scanning technology to use, document how to use it, and enable it within automated CI with the open source project
- publish community "RackHD" docker images to Docker Hub, updating on merges into master or 'releases' from RackHD

## API

## Discussion
 - https://groups.google.com/forum/#!searchin/rackhd/docker/rackhd/HcVRKBzUMW0/-iftQxnzAAAJ