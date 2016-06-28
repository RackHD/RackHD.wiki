# Event Notification: Rack

## Background

The work here is a follow on to ORFS-255 which gives the capability to manually add a node of type “rack” into the system with unique identifiers.  Once the rack node is added into the system, whether it be manually or through some sort of automated process in the future, the request is to provide an alert over AMQP.  Along the same lines, RackHD will need to provide an alert upon the removal of a rack node from the database.

## Goals

-	An alert is generated over the AMQP bus when a rack node is added into the system
-	An alert is generated over the AMQP bus when a rack node is removed from the system
-	These alerts will include the unique ID of the rack node along with the message including whether it was added or removed
-	Document the event in RackHD user guide and include an example of the AMQP event contents

## Dependency

For the new alerts to be tested and used we first need the capability to add and remove rack nodes from the system which will provided by this:
https://github.com/RackHD/RackHD/wiki/proposal-neighborhood-physical-topology

## Discussion

## API