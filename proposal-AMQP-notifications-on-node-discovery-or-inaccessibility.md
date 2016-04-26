# Alert on Node Discovery or Inaccessibility

## Background

Systems consuming data from RackHD would like to have specific notifications to know when new machines have been found (via passive or active discovery) for switches, compute servers, and PDUs. Additionally, a specific alert is desired if a node is removed.

## Success criteria

- alert on completion of any discovery (node, switch, PDU) passive, or active
 - alert should include link to the node URI in RackHD
- alert on when a node is no longer access
 - BMC inaccessible in the case of a compute server
 - Switch admin interface inaccessible in the case of a switch
 - PDU SNMP inaccessible in the case of a PDU
- alerts should be documented in the RackHD documentation including example content of the AMQP data

## API

## Notes

A skupack for the 3172T is in development here: https://github.com/RackHD/on-skupack/tree/master/cisco-nexus-3172T