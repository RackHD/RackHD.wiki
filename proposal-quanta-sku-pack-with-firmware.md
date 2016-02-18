# Quanta SKU Pack with firmware

(ORFS-166)

## Background

We have existing support for two quanta's, but prior to our implementation of SKUpacks and
coordinated files for that hardware. We'd like to package the definitions we have for the
Quanta T41 and D51 into the skupack formats and extend them for internal distribution to
support firmware updating to internally qualified versions of firmware for these two SKUs.

The deliverables outside of the firmware tooling & firmware itself (the sku definitions,
packs, etc) are to be contained in open source, with an internal deliverable just to EMC
where we've licensed relevant tooling and firmware versions.

## Goals

SKUPack for Quanta T41 and D51 hardware
 - workflows to validate and upgrade firmware with the following options
   - the firmware version should have a default of our internal version, but be overridable to a version
     provided at the time of workflow invocation
   - the workflow should use a firmware version built into the microkernel of the skupack by default
   - the workflow should accept a different firmware version in the workflow invocation call that has been
     uploaded via the /api/1.1/files API so that future firmware updates can be made without recreating
     the microkernel and SKUpack
   - the workflow should default to not rebooting (as needed) to finish the BMC/BIOS firmware updates, but
     also take an option that would allow it to reboot at the completion of the workflow. If the no-reboot (default)
     option is selected, it's expected that the end-user of the RackHD APIs will be responsible for rebooting and 
     verifying the firmware version independently.
   - the workflow to upgrade firmware should be capabable of being invoked in parallel on 2 or more
     machines without blocking the firmware verification/upgrade workflow processes
 - Documentation/example invocations for calling the workflow
   - in the form of invoking the workflow with the various options detailed about (reboot on/off, firmware version)
   - an example of a SKU definition update that would automatically invoke this workflow on identification of a new
     T41 or D51 relevant SKU
   - instructions for 3rd parties on where to download quanta BMC/BIOS from their website and how to create
     SKUpack with the BMC/BIOS firmware update tooling included
