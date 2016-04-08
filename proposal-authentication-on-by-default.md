# Authentication on by default

We've had configurable authentication available for several weeks now, and informally I've been asked repeatedly when we'll have it "turned on by default". This isn't a quick no-op operation, as there will be cascading issues to resolve with our demonstrations, documentation, and testing environment. That said, it puts us in a significantly more solid security posture, which aligns well with the work we stood up with the authentication, and continuing with the V2 RackHD API efforts that are underway currently. 

I'd like to propose that we enable authentication by default, and update our examples, documentation, testing, etc. to leverage explicitly bound north & south bond APIs, authentication on the north-bound API, and even a dummy SSL cert (or maybe one from LetsEncrypt) for our examples and demonstration. Since this is a pretty big foundational change, I'd like to propose that we aim for the end of June as a target date for completing this kind of transition - breaking down the work and such in our backlogs to shift us by June 30th, 2016. 

I don't want to overlay significant changes too closely, but this is something we should definitely get better positioned on this quarter.

Most of the heavy lifting to enable this is already complete, but we will need some careful coordination as we shift this, and as we shift to using Node4 (my earlier proposal today) as a default over this quarter.

## Goals

- update ansible/packer to have authentication on by default north-bound and binding north and south bound APIs to specific interfaces in that example
- determine what a relevant update to Docker would be, including considering Roland's earlier proposal of breaking on-http into microservices if that makes more sense
- update the documentation for the examples and demonstrations to use authentication + TLS
- update the web UI hosted on github to support a RackHD instance using authentication + TLS
- update our CI/integration testing mechanisms to validation authentication & TLS on by default for user APIs (north-bound interface)
- leverage the Redfish 1.0 SessionService and Roles URI endpoints and resources to handle administration needs for RBAC, password updates, etc.
- establish default privileges for the 2.0 RackHD API
- document how to establish the first use, and consider ease of use/setup improvements around that process for standing up RackHD

## Discussion

- https://groups.google.com/d/msg/rackhd/pW_CDrQlA0U/1Joen0OHBQAJ

Notes from the Core Committers meeting(https://groups.google.com/forum/#!topic/rackhd/pbTgDlMEH1Q):
* Local user exception - first user needs to be created: Need documentation and possible ease of use improvements around this.
* list of default privileges need to be established for 2.0 API
* Creating multiple swagger instances is a challenge, recommend role-based southbound route access control for V2.
* Tests use their own config file so can disable auth for testing and enable for production.
* Add authentication specific testing later.
  - when authentication breaks, only these tests should fail.
* Need testing for user routes, roles, and privileges.
