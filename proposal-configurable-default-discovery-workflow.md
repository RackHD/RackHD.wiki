# configurable default discovery workflow

## Background

The dynamic sku discovery workflow that is invoked today is hard coded to call discovery-sku-graph.js. Benno wants to create his own customized version of the discovery_sku_graph.js and replace the default discovery workflow with his customized workflow. This capability needs to be available at run time so he can swap in/out as needed without reinstalling RackHD. 

## Goals

* Add a new name/value pair in config.json for storing the injectableName of the discovery graph.
* Provide the capability to replace the default discovery graph can be overridden with a customized discovery graph.
* Update the runDiscovery profile to use the new discovery graph name/value pair stored in config.json.

## Success Criteria

* Verify default discovery graph works as intended when it is not overridden in config.json.
* Verify when a discovery graph name/value pair is provided, the correct workflow is called for sku discovery.  
* Verify switch discovery is not affected.

## Dependency

internal reference: [[ORFS-311|https://hwjiraprd01.corp.emc.com/browse/ORFS-311]]

## API

## Discussion
