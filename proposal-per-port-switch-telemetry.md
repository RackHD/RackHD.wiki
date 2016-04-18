# Per port switch telemetry

## Background

Initial default telemetry for switches was constrained to general information about the switch, defined at https://github.com/RackHD/on-tasks/blob/master/lib/jobs/snmp-job.js#L148-L181
 - interface bandwidth
 - interface state (up/down)
 - overall switch CPU load
 - overall switch Memory usage

We'd like to expand that set to include more details about the per port in the default telemetry feed for switches:
 - port name
 - port speed
 - tx/rx bytes
 - tx/rx dropped
 - tx/rx errors
 - tx/rx packets

## Goals

- expand default pollers set up after switches have been "discovered" (via either passive or active discovery) to capture additional metrics and include those metrics in regular telemetry events posted for the node being managed:
  - port name
  - port speed
  - tx/rx bytes
  - tx/rx dropped
  - tx/rx errors
  - tx/rx packets

## Success Criteria

- document the MIBs used to capture this information and expand the SNMP poller code to capture this data when a switch is discovered
- document the data format of the telemetry and provide sample data (published via AMQP) into the RackHD docs