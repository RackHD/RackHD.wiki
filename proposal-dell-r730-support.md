# Dell R730 server level 1 and 2 support

(ORFS-169)

## Background

The Dell R730 is coming up fairly commonly in usage, so we want to expand validation
of our discovery and OS installs (level 1) and BIOS/BMC firmware upgrading with the
relevant tooling legally available (level 2). The basis for this work is already underway
for Dell R630 and C6320 line of servers, so this is just expanding the SKU pack arsenal
to recognize another Dell SKU and validate that it works with our SKU pack releases.


## Goals

- Validation of dmi, ipmi, lspci, lshw catalog parsing to verify all nics are identified
- Validation of OS install workflows
- Validation of firmware tooling and support firmware upgrade (BIOS/BMC(iDrac)) with RackHD workflow for a Dell R730
- Internal release of a SKU pack and workflow that supports the BIOS/BMC upgrades and our OS provisioning workflows
- Documentation for the open source community on how to assemble the SKU pack with resources they download from Dell


## API
