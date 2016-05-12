# SSDP / uPNP Support

(from ORFS-136)

## Background

Intel and AMI based BMC's all (apparently) support and expose a service beacon using the SSDP protocol (https://en.wikipedia.org/wiki/Simple_Service_Discovery_Protocol). Right now discovery in RackHD is via two methods - 1) telling RackHD about a machine using the REST APIs to post a new node and 2) the default method of enabling RackHD to add any machine that attempts to PXE boot against as a new node, leveraging a default "discovery" workflow.


## Goals

- Investigate the specifics of what intel and AMI BMC's present via SSDP
- Advertise RackHD API services through SSDP
  - Add SSDP servers for each API endpoint
    - RackHD 1.1 API
    - RackHD 2.0 API
    - Redfish 1.0 API
  - Add UPnP 1.1 compatibility (device, service descriptors)
- Search for SSDP advertisements on the southbound network
  - Write controller to handle SSDP/uPnP advertisements.  For BMC that advertises itself, gather service information, create necessary lookup entries, nodes, and trigger discovery workflows using service information (access BMC out-of-band, set PXE boot device, reset compute host, etc.).
  - Using Intel/AMI based BMC's that support SSDP/uPnP,  validate SSDP controller can search and find their USN (unique service number) and handle advertisement. 
- A new section in the RackHD User's Guide is added to document this feature.

## API
