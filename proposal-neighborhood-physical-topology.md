# Neighborhood physical topology

## Background

The goal here is around creating relationships between nodes within the system starting at the rack level and working down to the various nodes in the system. Currently there is no support, whether it be automated or manual, to add a node into the system to represent a rack.  Also at this point, automated discovery of a rack is impossible since we do not have the necessary components (i.e. intelligent PDU, intelligent rack).  So the request here would be around adding support to establish those relationships whether it be between a rack and a switch, a rack and a compute node, or a rack and an enclosure.  On the flip side, when a rack node is removed from the system (database) we need to realize this and update the switch, compute node information to also remove the relationship information.  These features are dependent on the manual capability of creating/deleting a node of type "rack" which is covered in another functional specification.

## Goals

-	Ability to create a relationship between a rack node and one or more network switches contained within that rack through a 2.0 API
-	Ability to create a relationship between a rack node and one or more compute nodes contained within that rack through a 2.0 API
-       Ability to create a relationship between a rack node and one or more enclosure nodes contained within that rack through a 2.0 API
-	Ability to automatically remove the above relationships if the rack node is removed from the database

## Dependency

The goals in this ORFS have work items in it that are dependent on another ORFS.  Specifically the work around manually creating and removing nodes of type "rack". The proposal for that work is contained here:
https://github.com/RackHD/RackHD/wiki/proposal-passively-add-remove-a-rack-node

## API

## Discussion