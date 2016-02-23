# Ubuntu OS install

- (ORFS-167)

## Background

We had SLES install functional with it's network installer mechanism quite some
time ago, but hadn't brought that forward to match alignment with CentOS/RHEL/ESX
OS install workflows to also specify post-OS install static network configurations.

## Goals

- Create an Ubuntu OS.Install workflow
  - should leverage same parameters as the CentOS OS.install for the following
    - static network configurations
    - root password
    - remote repository location
    - OS version for multiple versions of Ubuntu
  - default to installing Ubuntu 14.04.3 with the relevant repository available
  - optionally install Ubuntu 15.10 and Ubuntu  with the relevant repository available
- Documentation
  - add user's guide documentation on how to configure a remote Ubuntu repository
    leveraging the RackHD proxy configuration
  - add user's guide documentation/example on how to invoke a Ubuntu install
    workflow based on the user's guide install documentation

## related github issues

 - https://github.com/RackHD/RackHD/issues/50