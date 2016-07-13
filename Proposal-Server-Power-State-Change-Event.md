# Event Notification: Server Power States

- (ORFS-249)

## Background

RackHD makes active use of events on an AMQP bus, including task and workflow notifications and events, logging events, and capturing telemetry from hardware and presenting live data streams via pub/sub using this AMQP feed.  A new requirement has been generated where RackHD needs to publish an AMQP event upon power state changes of the server nodes under management.  This server power state change event will be used to avoid having to poll for changes in the infrastructure using RESTful API calls.  

## Goals

- An AMQP event will be generated upon server power state change. States Include: Powered ON and Powered OFF.
- The event should include the server’s unique object ID.
- The event should include the new power state and the power state it changed from.
- The event should incude a URI where additional details can be looked up (if additional details are available).
- The event should be documented in the RackHD User’s Guide and include an example of the AMQP event contents.

## API
