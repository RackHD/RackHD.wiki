# Platform-A Discovery, Composability, Telemetry, and FW Support

- (ORFS-121)

## Background

Platform A is an internal EMC platform that hosts a redfish interface. RackHD needs to provide a general set of functions like discovery/telemetry/bootstrap/reboot/pcycle for the platform and for the elements within the platform. 

Development of these particular features were prioritized for POC demonstrations.  New features, in addition to extending features developed out of this proposal, will be tracked in separate proposals.

## Goals

- Platform Discovery
  - Extend the existing support for platform discovery to include Platform-A.  This includes a single CPU compute node and an NVME based storage node.  
- Catalog Information
  - Genealogy information is cataloged from
    - Chassis Manager (CM, PSU, Fans)
    - Single CPU Compute Element (CPU, Mem, Storage, BMC, CMD)
    - NVME based Storage Element (Storage, BMC, CMD) 
  - Catalog information also includes any FRU data and slot location of element
- Composition and Re-composition of Logical Servers
  - Track the state of each element (available or allocated) 
  - Compose a logical server based on configuration request with single CPU Compute element and NVME based storage element
  - OS and Workload Deployment to a Logical Server
  - Expand logical server to include additional resources
  - Decompose a logical server 
  - Pave and Level a logical server 
    - Free up/ the resources, wipe content from drive, put back in the “resource pool”.  
- Telemetry
  - Gather Power (PSU) usage telemetry data at the element and platform level (Unavailable at the time of the demo)
  - Gather Environmental (temp and fan speeds) telemetry data
  - Gather System telemetry data ( Genealogy associated with logical servers)
  - Gather Element telemetry data (Genealogy associated with elements)
  - Gather Processor telemetry data (Genealogy, thermal, and utilization)
  - Gather compute element telemetry data (Genealogy, CPU, mem, utilization and performance data)
  - Gather DIMM telemetry data (Genealogy, thermal, and utilization)
  - Gather Drive telemetry data (Genealogy)
  - Gather Chassis telemetry data (Genealogy)
  - Gather VPD telemetry data (Cached copies of VPDs)
  - Subscribe to available alerts from chassis manager (Unavailable at the time of the demo)
  - Gather available logs from logical servers
  - Gather available logs from chassis manager (Unavailable at the time of the demo)
- FW Version and FW Update  (Unavailable at the time of the demo)
  - FW Components include:
    - Chassis Manager FW (CM, PSU)
    -	PSU
    - Single CPU Compute Element (BIOS, BMC, CMD)
    - NVME based Storage Element (Drive, BMC, CMD, Raid) 
- Completion of these goals is dependent on the “Redfish Discovery” Functional Specification being complete.

## Success Criteria

Successful completion of this functional specification consists of the completion of all above goals and validated on actual Platform-A hardware.  
