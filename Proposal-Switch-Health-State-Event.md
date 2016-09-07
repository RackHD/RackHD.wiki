# Event Notification: Switch Health State

- (ORFS-281)


## Background

RackHD makes active use of events on an AMQP bus, including task and workflow notifications and events, logging events, and hardware telemetry presented through data streams via pub/sub using this AMQP feed. A new requirement has been generated where RackHD needs to publish an AMQP event upon health state changes of the switch nodes under management.  If a health state change occurs, it must provide an event to notify higher level software layers of the state change on a node under management. This event mechanism will allow the higher level software time to take appropriate action. 


## Goals
- RackHD shall monitor the basic health state of switches by monitoring specific data found at specific OIDs.  The SNMP MIB OIDs shall be monitored and an alert over AMQP shall be generated if the event is considered to be an error. 
- For basic switch health, RackHD shall monitor the following:
  - Power supply module health
  - Fan module health
  - Temperature Sensors for critical components w/associated limits 
  - Interface admin and operational status 
  - Interface input and output error status 
  - Management port input and output errors status
- The Alert message shall include: the node ID, event level (WARNING or CRITICAL), and error information in plain text in the alert message.
- RackHD shall report a WARNING type of alert over AMQP if it fails to reach any of the switch OIDs. 
- Rackhd shall report error events from the time the SNMP poller starts. Each event shall only be reported once when the event is first detected.
- RackHD shall report a WARNING type of alert message if it fails to reach any of the switch OIDs.  
- RackHD shall not report pending states.
- RackHD shall not report when an error event clears. 
- This feature shall be developed and tested for the following switches: Cisco 3048, 9332, 9372.
- RackHD reports events based on action described in the table at the following link: https://docs.google.com/spreadsheets/d/1JFCJkm1TIXQeXo9mHWC_waoz3X2TdIVQOG3lWyz9pcw/pubhtml

## API

