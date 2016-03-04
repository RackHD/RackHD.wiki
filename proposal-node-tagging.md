# Node Tag and Label System
(from ORFS-155)

## STATUS: COMPLETED
## Background

Identified the need to be able to assign tags to a node and act on pools of nodes based on tags. Examples tags can include “quarantine”, “allocated”, “unallocated”, “provisioned”, etc…  


## Goals

* Add a key for an array of tags to the node model.  
* Add APIs to GET/POST/DELETE tags to be applied automatically to nodes based on rules
* Add APIs to GET/PATCH/DELETE tags to be applied manually to nodes


## API

* PATCH /nodes/:nodeid/tags - Add a list of tags to a node
* GET /nodes/:nodeid/tags - Get a list of tags on the node
* DELETE /nodes/:nodeid/tags/:name - Remove a tag from a node
* POST /tags - Create a tag with a set of rules
* GET /tags - Get a list of all tags
* GET /tags/:name - Get information about a tag
* GET /tags/:name/nodes - Get a list of nodes that have the tag
* DELETE /tags/:name - Delete a tag
* POST /tags/:name/nodes/workflow - Run the workflow on all nodes with the given tag

