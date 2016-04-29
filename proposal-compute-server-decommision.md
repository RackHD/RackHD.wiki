# Compute server decommission workflow

## Background

We want to have a workflow that we can use to prepare a physical machine for decommissioning, where we clear the data on the existing drives and does a simple wipe of data from those devices as well as clears the BMC credentials, resetting to a single administrative username/password as provided to the workflow or from workflow defaults, removing other BMC credentials.

When secure erase tasks are available, we would like to have a workflow option to utilize the secure erase technology.

## Goals/Success Criteria

 - a workflow to decomission a compute server with options
   - username/password for BMC access
   - toggle secure erase on/off
 - the workflow should wipe all existing drives of data
   - leveraging secure erase if enabled
   - simply erasing the drives if not, including removing any software raid details and disk partitions
   - if a RAID controller is available, the logical drives should be left as they are.
 - a single administrative BMC credential should be added or changed with a default of `admin`/`admin`, or leveraging the username/password provided as options to the workflow
   - all other BMC credentials should be removed
 - all pollers for the relevant node should be stopped and removed, and active monitoring ceased
 - this workflow should include documentation for the options and example details of how it can be invoked
 - we should support our Intel, Dell, and Quanta hardware tooling

## API
