# Extend microkernel builds to generate CentOS based Microkernel

## Background

Some tooling that we want to be able to use isn't easily supported under Debian based systems - which is our default microkernel setup. For these environments, it would be significantly easier if we could create overlays that layered onto a CentOS based system, leveraging the Redhat based tooling and RPM setup for tools that are natively supported in that OS first.

Razor's microkernel uses CentOS/LiveCD technology as a base, if that reference is of value. Originally code hosted for that at https://github.com/puppetlabs/Razor-Microkernel, the most recent version for building Razor microkernels based on CentOS 7.0 is https://github.com/puppetlabs/razor-el-mk.

## Goals

- Work through the process of creating a CentOS based microkernel
  - investigate liveCD as a base mechanism
  - if/how overlay filesystems can be supported
  - verify mechanism for creating a CentOS overlay if it's different from the Ubuntu overlay creation
- Document the process for creating the CentOS microkernel in the RackHD dev guide
- extend code in https://github.com/RackHD/on-imagebuilder to build a centOS based microkernel
  - add into TravisCI for normal builds, build products to be hosted in Bintray like our other binaries
- Document how to run and create the CentOS microkernel
- Make an example overlay with an RPM based tool and document how than can be used with existing graphs

## API

## Discussion
