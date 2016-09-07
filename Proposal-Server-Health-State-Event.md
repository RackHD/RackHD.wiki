# Event Notification: Server Health State

- (ORFS-250)

## Background

RackHD makes active use of events on an AMQP bus, including task and workflow notifications and events, logging events, and hardware telemetry presented through data streams via pub/sub using this AMQP feed. A new requirement has been generated where RackHD needs to publish an AMQP event upon health state changes of the server nodes under management.  If a health state change occurs, it must provide an event to notify higher level software layers of the state change on a node under management. This event mechanism will allow the higher level software time to take appropriate action. 


## Goals
- RackHD shall monitor the basic health state of servers using BMC SEL logs.  The SEL log will be scrubbed and CRITICAL events or WARNING events will be published to AMQP.
- The Alert message shall include: unique node ID (to identify the node that reported the SEL entry), event level (WARNING or CRITICAL), and SEL log information.
- "Ignore" or "Platform Specific" events per the table below shall not be reported. 
- RackHD shall ignore all existing SEL events and only interrogate new SEL events from the time the IPMI poller starts. Each event shall only be reported on once.
- RackHD shall report a WARNING type of alert over AMQP when the SEL Log Full is reported. 
- RackHD shall not automatically clear the SEL log when the log is full. 
- This feature shall be developed and tested for the following servers: Platform-H, Platform-R (KP and TP), and Dell R730xd.
- RackHD reports events based on action described in the table at the following link: https://docs.google.com/document/d/1dT9vHCsmqaWu9xQXauf_2qPKN7RfI6qbjk0RdjxWNs8/pub

## API


