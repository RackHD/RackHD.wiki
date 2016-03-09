# Platform-H SKU pack

(from ORFS-174)

## Background

EMC has an internal Intel based platform that we want to verify (Platform-H)
to support internal hardware needs for one of our business units. We want to
make sure our tooling functions to discovery this platform and that our default
workflows function for base OS installation.

With the addition of the concept of [SKU packs](../in-progress/sku_packs.md) we
want to create package any workflows, profiles, templates, microkernels, and SKU
definition stanza's in that format if needed in addition to defaults or
existing reference workflows, etc.

## Goals

 - Validation of dmi, ipmi, lspci, lshw catalog parsing to verify all nics are identified
 - Discovery:
   - product name
   - part number
   - serial number
   - macaddress of all nics
   - CPU count, speed
   - DIMM count
 - Workflows
   - default firmware version for internal use - validate and update to if needed
 - OS installation
   - CentOS/RHEL
   - ESXi 6.0
   - SUSE

## API
