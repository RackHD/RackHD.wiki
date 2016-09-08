# decouple dhcp/lookup api

## Background

As a sysadmin, I want to provide my own IP addresses for discovery and not rely on RackHD DHCP server so that I can have an entire discovery flow that’s entirely decoupled from DHCP. RackHD will leverage some interactions with an underlying system to “report in” the IP addresses.
Note: Need to make sure ARP cache isn’t getting overwritten with data (https://github.com/RackHD/RackHD/issues/367).
Note: This overlaps with the bug at https://github.com/RackHD/RackHD/issues/335, and with Andrew’s proposal at https://groups.google.com/forum/#!topic/rackhd/I81Tl2qkQMI

## Goals

* RackHD must provide a southbound API for an external system to post in MAC/IP data.
  * Note: Disabling DHCP is already available by configuring through the dhcpd.conf file. 
* The RackHD ARP Cache Poller can be enabled/disabled to prevent ARP cache from being overwritten.
* Provide documentation on how to enabler/disable the ARP Cache Poller and provide an example installation/workflow.


## Success Criteria

* Verify southbound API can successfully post in MAC/IP data and have it get written to the ARP cache.
* Verify ARP Cache Poller can be enabled/disabled.
* Verify when ARP Cache Poller is disabled it doesn't overwrite ARP cache. 
* Verify documentation exists on how to enabler/disable the ARP Cache Poller and provide an example installation/workflow.

## Dependency

internal reference: [[ORFS-310|https://hwjiraprd01.corp.emc.com/browse/ORFS-310]]

## API

## Discussion

* https://groups.google.com/forum/#!topic/rackhd/I81Tl2qkQMI