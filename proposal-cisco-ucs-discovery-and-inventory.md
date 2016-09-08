# Cisco UCS discovery and inventory 

## Background

We want to add support to RackHD so that it knows how to communicate with an existing UCS manager, collect information about it, and provide orchestration extensions (tasks/workflows) that allow us to work with a UCS Manager to reflect up information.

## Goals

* capture data about the UCS environment after it's been set up:
  * Server information (after they've been defined in UCS)
  * Utilizing UCS to discover these servers and their details (virtual nics, HBAs, etc)
  * Capture server → FEX → Interconnect topology - possibly reflect this in a redfish configuration where we can apply network or HBA interconnects
* UCS Manager as an OBM service
  * set PXE boot for a server
  * power cycle a server
* Polling/telemetry capture
  * possibly capture data about the environment (what's available? SNMP? Netflow? for FEX/Cisco Interconnects)
    * Netflow seems to be available
  * UCS manager has its own alerts - unknown if they're pub/sub or need to be polled
  * Unclear how to capture information on FEX utilization

## Dependency

internal reference: [[ORFS-302|https://hwjiraprd01.corp.emc.com/browse/]]

## API

## Discussion
