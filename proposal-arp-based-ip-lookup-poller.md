# Arp based IP lookup poller

(ORFS-171)

## Background

The monorail workflow engine uses an IP address to Mac-address lookup mechanism
to support taking requests to TFTP and HTTP and propagating them as events into
the workflow mechanisms, mapping those requests to nodes. The nodes are primarily
identified by mac-addresses internally, and to support an external system handing
out IP addresses (i.e. a completely external DHCP service/system), we need to
keep a bit of track of what's current for IP address to nodes.

The current RackHD system utilizes a recurring effort to track and ingest the
DHCP leases file as a marker of that system. That precludes RackHD supporting
an entirely external source of dynamic IP addresses. Other options include
leveraging the OS's arp cache (including refreshing it when necessary).


## Goals

- Create an arp-cache poller that can serve the same purpose to provde IP address
  to mac-address lookups
- Set a configuration option to support using either the existing lease poller
  mechanisms or an OS-level arp-cache poller to provide the IP address lookup.
- Documentation for the open source community on the configuration and setup for
  both options.
  

## API

## Discussion

https://groups.google.com/forum/#!topic/rackhd/of_qfrdU_v8