# Action Items
- CI
    - Look through issues we already know about and prioritize them in parallel to dedicated CI system efforts
    - need triage/prioritizing of issues that come out of test failures -> assigning work out and making sure fixes go through
    - ~~create jenkins dashboard in addition to/as alternative to e-mail digest~~
- Authentication
    - Need to document local user exception
    - Need to define roles for 2.0 API.
    - Create authentication specific tests.
- Switch to Node 10
    - Need to complete hardening effort prior to switch.
    - Should create issues in pivotal to track things we can do in parallel (documentation, automation/installation updates, etc).

# Topic Backlog
- Do we want to add northbound Redfish EventService support (or rely exclusively on AMQP pub/sub framework).  
- How do we want to define northbound Redfish Managers resource (typically associates with things like BMC's or other management subsystems).
- how do we want to package sku-specific binaries when they are self-contained (do we embed in a new overlay, or do we just download on demand from sku-specific static files?)
- docker support and success criteria
- any opinions or guidance on anything else in the “unscheduled” work items bucket or other efforts/features that aren’t listed there that you think would add a significant value proposition to RackHD.
- Adding SSDP support

# Meeting notes
- [4/16/2016] (https://github.com/RackHD/RackHD/wiki/4-6-16-Core-Committer-Meeting-notes)