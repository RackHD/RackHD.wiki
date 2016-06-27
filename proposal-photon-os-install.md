# Photon OS Install
- (ORFS-254)

## Background

Photon OS™ is a minimal Linux container host, optimized to run on VMware platforms. RackHD needs to add Photon to the list of supported OS it is capable of deploying.

## Goals

- Create a Photon OS install workflow
- Should support same parameters as the ESXi install as possible for the following
   - static network configurations
   - root password
   - remote repository location
- Should support some additional ability to config for the following
   - configure a network device using its physical MAC address in the parameters for an OS installation
   - configure the uplinks to a network switch using the physical MAC addresses of the uplink ports in the parameters for an OS installation
   - configure Network Time Protocol (NTP) in the parameters for an OS installation
   - setup VLAN
- Documentation
  - add user's guide documentation on how to configure a remote Photon OS repository leveraging the RackHD proxy configuration
  - add user's guide documentation/example on how to invoke a SLES install workflow based on the user's guide install documentation