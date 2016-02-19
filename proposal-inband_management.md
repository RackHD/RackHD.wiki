# In-band management/workflow support

(from ORFS-143)

## Background

Extending the concepts of workflow orchestration to have more knowledge and (potential) access to systems after the OS has been laid down means extending in a number of new ways. Knowing about network configurations and connections, access via SSH to the host OS, and the potential to grab significant and additional telemetry or install additional packages. The first steps to this are to enable SSH access to a HOST OS and to reflect similar information in our data models/API resources


## Goals

- add representation and appropriate schema for nics and networks to compute nodes, switches, including VLAN specific interfaces
- add representation of an IP address and credentials to inquire for OS level details
  - workflow task to use this mechanism to capture OS package w/ versions and store them in a catalogs to include package collection
  - expand workflow tasks to arbitrary SSH commands with credentials from node
       (https://github.com/mscdex/ssh2, https://github.com/tsmith/node-control, https://github.com/mikeal/sequest)
  - expand catalogs to include an OS-level view of network connections as a catalog - nics (interface names for the OS), IP address, gateway, subnet mask, and VLAN if provided/appropriate
  - enable IP lookups to support mapping any data from Ip addresses assigned to compute servers so that ancilliary services can know which node this relates to
  - workflow task to set in an updated SSH Key
  - workflow task to SSH into a switch to set the switch into ZTP/boot mode to reset it
  - extend OS.Install workflows to leverage an in-band connection to verify that the machine is responding via SSH prior to completing the OS.Install workflow

## API

## Discussion

https://groups.google.com/forum/#!topic/rackhd/MBHMujSuH5A