# Document events from workflows and telemetry


## Background

Our system makes active use of events on an AMQP bus, including task and workflow notifications and events, logging events, and capturing telemetry from hardware and presenting live data streams via pub/sub using this AMQP feed. None of the structure of this information is documented, although we have and use common conventions for these efforts. In short, we want to support our AMQP events as first class data APIs from RackHD.

## Goals

- Document the conventions used in https://github.com/RackHD/on-core/tree/master/lib/protocol and the data structures for events from the RackHD system so that external systems can use this information
- Where REST API endpoints providing URI resources that can map to related events, call out the URIs and add documentation to the relevant events to the REST API documentation (for example, task or workflow completion events)

## API

## Discussion
 - 