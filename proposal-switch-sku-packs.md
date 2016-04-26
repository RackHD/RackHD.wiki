# Switch SKU packs

## Background

There's a number of switches that we want to have SKU definitions for in order to accomodate passive discovery and unique identification with some existing switches we use.

## Goals

- Create SKU packs for the following switches
  - Cisco 3172
  - Cisco 3132
  - Cisco 3164
  - Brocade 6740

## Success Criteria

- create SKU pack catalog definitions for the switches to be used with passive discovery

## Discussion

@benbp There are some active discussions about the concept of skupack inheritance, which were in large part inspired by some of the design problems encountered writing SKUs and logic for switch discovery. I would say that part of the success criteria for this should be linked to the progress of those discussions (i.e. generic Cisco skupack + model-specific skupacks that inherit from it).

Also, a skupack for the 3172T (but generally applicable to other NXOS/Nexus switches other than boot filenames) is in development here: https://github.com/RackHD/on-skupack/tree/master/cisco-nexus-3172T