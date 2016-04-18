# Per port switch telemetry

## Background

Initial default telemetry for switches was constrained to general information about the switch, defined at https://github.com/RackHD/on-tasks/blob/master/lib/jobs/snmp-job.js#L148-L181
 - interface name
 - interface bandwidth/utilization
 - interface state (up/down)
 - interface speed
 - interface MTU
 - overall switch CPU load
 - overall switch Memory usage

And example of the existing "port" stanza is:

```
{
     "OutputUtilization": "0.0140137066667",
     "Mtu": "9212",
     "InputUtilization": "0.0114232933333",
     "State": "up",
     "Oem": {},
     "PortName": "Ethernet1",
     "Speed": "1000000000"
}
```

We'd like to expand that set to include more details about the per port in the default telemetry feed for switches:
 - tx/rx bytes
 - tx/rx dropped
 - tx/rx errors
 - tx/rx packets

## Goals

- expand default pollers set up after switches have been "discovered" (via either passive or active discovery) to capture additional metrics and include those metrics in regular telemetry events posted for the node being managed:
  - tx/rx bytes
  - tx/rx dropped
  - tx/rx errors
  - tx/rx packets

## Success Criteria

- document the MIBs used to capture this information and expand the SNMP poller code to capture this data when a switch is discovered
- document the data format of the telemetry and provide sample data (published via AMQP) into the RackHD docs

## Discussion

- https://groups.google.com/d/msg/rackhd/cm_uT9UuoPY/Z4tkgH9jAwAJ