# node registration task

## Background

Today, when a new node is discovered, RackHD provides an alert notification to inform higher level software new hardware has been discovered. The higher level software then needs to make a request to RackHD to get the details of the new node. In order to optimize this process, both Benno (ISD) and Edgar (NFV) have made similar requests to have RackHD automatically post node details of newly discovered nodes. The capability should be delivered as a Node Registration workflow task that registers a node using an HTTP POST/request with node data included within it. 

Use Case: A user customizes the the Discovery workflow (internal reference ORFS-311/[[proposal-configurable-default-discovery-workflow]]) to include the Node Registration task so when a new node is discovered, the Node Registration task is executed posting information to specified location. For example, RackHD may POST back to Puppet Master instance to register a node.

## Goals

* RackHD must provide a new Node Registration workflow task that uses HTTP POST to send block of data containing details of the newly discovered node to a specified URI.
* RackHD must provide a way for the user to specify the request URI address in the HTTP POST request for the Node Registration workflow task. 
* The Node Registration workflow task must meet all workflow task requirements. .
* The Node Registration workflow must report the following node data by default: MAC, IP, and unique ID of newly discovered node.

## Success Criteria

* Verify the request URI address can be customized.
* Verify Node Registration triggers an HTTP POST and encapsulates node data.
* Verify the Node Registration workflow task can be added to the discovery workflow.
* Verify Node Registration workflow task works with server nodes, switch nodes, and iPDUs.

## Dependency

internal reference: [[ORFS-303|https://hwjiraprd01.corp.emc.com/browse/ORFS-303]]

## API

## Discussion
