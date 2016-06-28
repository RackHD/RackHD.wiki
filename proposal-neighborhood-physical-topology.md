# Neighborhood physical topology

## Background

The goal here is around creating a hierarchy of nodes within the system starting at the rack level and working down to the various nodes in the system. Currently there is no support, whether it be automated or manual, to add a node into the system to represent a rack.  Also at this point, automated discovery of a rack is impossible since we do not have the necessary components (i.e. intelligent PDU, intelligent rack).  So the request here would be around adding support to allow manual creation of a rack node.  And then create the relationship between the rack node and the nodes contained within including switches and compute nodes.

## Goals

-	Ability to create a new rack node manually through a 2.0 API. The new node should be uniquely identified in the database through an ObjectID and should be of type “rack”. The API should be able to take parameters to further identify the rack (i.e. “identifiers” field) as well as a field (i.e “encloses”) which lists the nodes contained within
-	Ability to create a relationship between a rack node and one or more network switches contained within that rack through a 2.0 API
-	Ability to create a relationship between a rack node and one or more compute nodes contained within that rack through a 2.0 API
-	Ability to delete a rack node manually through a 2.0 API

## Dependency

The goals in this ORFS have work items in it that are dependent on another ORFS.  Specifically the work around automatically creating the relationship between switch nodes and compute nodes when compute nodes are discovered and cataloged is contained here: https://github.com/RackHD/RackHD/wiki/proposal-discover-network-topology

## API

## Discussion