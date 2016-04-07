# WS-MAN CIM southbound protocol support

## Background

Dell hardware systems leveraging iDrac are currently integrated with RACADM to use a CLI mechanism to interrogate, provide firmware updates, etc. While effective and quick to implement, it has the drawback of being subject to changes with versions of RACADM and even gaps in different generations of Dell hardware. As an alternative, Jon Hass suggested that we seriously consider the WS-MAN interfaces for directly interacting with iDrac when Dell gear is available.

Here is the latest WSMAN API Profile spec for Storage:

- http://en.community.dell.com/techcenter/extras/m/white_papers/20442352

Here is the link for the overall collection of iDRAC WSMAN API specs and related materials.

- http://en.community.dell.com/techcenter/systems-management/w/wiki/lifecycle-controller

Look over the info in the Storage Profile to see if it addresses the requirements.  iDRAC used in conjunction with ISM (iDRAC Services Module – a small footprint agent that provides iDRAC access to OS level info) interfaces with SW RAID, HBAs, etc. and may provide needed info on a wider set of storage information… We can answer specific questions and bring in the storage instrumentation developers if necessary to help.
 
Not sure what is needed regarding references to iSCSI … the NIC/CNA iSCSI (firmware and offload) configuration API is described in this profile:
- http://en.community.dell.com/techcenter/extras/m/white_papers/20442347

Dell has several encapsulations and libraries that can be used to abstract away the complexities of utilizing WSMAN and we can talk through the optimal integration approach when it looks like the data needed is available.

Additionally, here are some links for info about the Import/Export of System Configuration Profile (currently a XML file… JSON format support coming in 14G timeframe) that I have brought up before.  Several mgmt. apps utilize the data organization as the basis for “templates” for server and component configurations that are applicable across generations and models… and I could imagine this approach working to establish “templates” in rackHD

LC Mgmt Profile(Sections 8.18, 8.19, 8.27):
- http://en.community.dell.com/techcenter/extras/m/white_papers/20442345

SCP Schema guide (see chapter 11):
- http://en.community.dell.com/techcenter/extras/m/white_papers/20270305

## Goals

- WS-MAN southbound protocol implementation for an OBM service:
  - power on, power off, power cycle, set PXE boot, power status
- WS-MAN based workflow task for invoking firmware update
- WS-MAN based task for "discovering" data about Dell hardware
  - integrated NICs and configuration
  - integrated RAID controllers
    - disk status (physical & virtual)
    - exposure of SMART counters where available
    - mapping physical to virtual disks
- WS-MAN based poller for capturing telemetry data
  - power supply status
  - fan status
  - temperatures available
  - error/event log
- identify future possible workflow tasks and implementation possibilities for product mgmt to review

## API

## Discussion
 - https://groups.google.com/forum/#!topic/rackhd/-KEBtXdBnKM