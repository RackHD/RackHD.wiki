# Event Notification: Heartbeat

- (ORFS-245)

## Background

RackHD makes active use of events on an AMQP bus, including task and workflow notifications and events, logging events, and capturing telemetry from hardware and presenting live data streams via pub/sub using this AMQP feed.  A new requirement has been generated where RackHD needs to publish an AMQP event to show RackHD is alive and the eventing services are working.  This heartbeat event will be used to avoid having to poll for changes in the infrastructure using RESTful API calls.  

There is no implication of “system health check” associated with this heartbeat event, the intention is for a simple mechanism to let listening systems know the eventing services are working vs. any detailed health/service status association.


## Goals

- A Heartbeat AMQP event will be generated at a default 10 second interval.
  - The event should include link to the node URI in RackHD
  - RackHD is a collection of microservices where each microservice has an “eventing “service: dhcpproxy, tftp, http, scheduler (taskgraph), runner (taskgraph) and the websocket (on-wss).  Each microservice will publish its own heartbeat event and payload of the event should include the identity of the service sending the event..
- The interval of the heartbeat event should be configurable / programmable. 
- The heartbeat event should be documented in the RackHD User’s Guide and include an example of the AMQP event contents


## API

