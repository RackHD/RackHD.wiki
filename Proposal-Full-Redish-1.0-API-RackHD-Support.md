# Full Redfish 1.0 API RackHD Support

•(ORFS-173)

## Background

This effort will complete the development of the RackHD Northbound Redfish 1.0 Compliant APIs. This aligns with the "Redfish Discovery" feature development where RackHD will soon support interrogating a remote machine with a standardized RedFish 1.0 specification and creating the relevant compute node and catalogs.  This will help provide a common data model view for the underlying catalogs of interrogated data. 

## Goals
•Develop Redfish 1.0 Compliant APIs in RackHD for /Managers  
•Develop Redfish 1.0 Compliant APIs in RackHD for /AccountService  
•Develop Redfish 1.0 Compliant APIs in RackHD for /SessionService  
•Develop Redfish 1.0 Compliant APIs in RackHD for /EventService  
•Develop Redfish 1.0 Compliant APIs in RackHD for /ManagerAccounts  
•Develop Redfish 1.0 Compliant APIs in RackHD for /Registries  
•Develop Redfish 1.0 Compliant APIs in RackHD for /Roles  
•Develop Redfish 1.0 Compliant APIs in RackHD for /Schemas  


## Success Criteria

Successful completion of this functional specification consists of the completion of all above goals, have corresponding unit and functional tests passing in RackHD CI, and documented in the RackHD User's Guide (http://rackhd.readthedocs.org/en/latest/rackhd/index.html).  

## Q&A from Slack

joseph.heck [11:25 AM] 
> @tcapirchio @tjlarso3 @jgolio & @mattgam :: @brianparry came up with a good question related to the Redfish 1.0 northbound spec as it pertains to the RackHD (and even OnRack) implementations - wanted to through it out here to understand the original product intent to help guide a solution.

[11:27] 
> Redfish 1.0 includes some pieces in the spec that are specific to user accounts and authentication to the redfish endpoint. It’s not far off what we’re doing for authentication in OnRack (or RackHD) today for the APIs. In our current implementation, we’ve been setting it up as OnRack/RackHD is ​*the*​ redfish endpoint, and the relevant machines are all referenced under /Chassis as elements there. There are objects at that top level that are then assumed to be shared- including “Tasks”, “SessionState”, and “AccountManagement”.

[11:29] 
> Tasks maps beautifully to our workflows, but the AccountManagement proves to be a bit tricky. In particular, if we only apply it to a concept of users/passwords and token authentication at the redfish endpoint (i.e. OnRack/RackHD), then there’s no means of mechanisms to represent the underlying machines’s BMC user’s and passwords. The abstraction that was set up in the protocol very much assumes that they’re the same.

[11:30] 
> Was part of the intent of the redfish 1.0 work to act like a proxy - expose a “redfish 1.0 API” to each node, which would imply that AccountManagement is per node and should apply there, or that it was meant as a purely aggregate endpoint (in which case it provides no means of dealing with changing IPMI user/password settings through the Redfish API)?

> the relevant spec - @brianparry was asking as he driving his team into the implementation of the AccountManagement and authentication mechanisms.

joseph.heck [11:32 AM] 
> ^^ either way we have some leaky abstractions here, since the spec was really written to represent single or relatively small sets of hardware, not racks at a shot. Looking for insight on original intent to help guide which we should break, or encourage change, in the SPMF spec related to this in hardware aggregation.

[11:36] 
> (FYI: http://redfish.dmtf.org/redfish/v1 <— redfish explorer makes it pretty easy to see what’s top level vs. under Chassis, and highlights some of the heart of this question)


----- Today February 25th, 2016 -----
tcapirchio [8:15 AM] 
> If I understand the question, the intent of the original ask was for OnRack/RackHD to be the aggregate (single end point) for the managed nodes and it would manage the underlying hardware endpoints.  In the case of a server, the user wouldn't know if the managed node had a Redfish implementation  or IPMI implementation on the BMC.

joseph.heck [9:09 AM] 
> @tcapirchio: so am I reading it correctly that this would lean towards some mapping of accountService to a per-node basis? That kind of functionality is something we want to support, and not hide/cover over?

joseph.heck [11:08 AM] 
> (I need a touch more exposition on what it means to had a redfish API over an aggregate set of nodes - what the intent is there? Aggregation as a value prop I get - beyond I thought we were aiming to "expose as redfish” all target machines, and where the Redfish spec applies strangely to aggregate vs. individual nodes, we should lean towards the side of enabling redfish capabilities (so like the account service) for each piece of hardware we’re managing, rather than trying to apply that concept to the authentication to OnRack/RackHD. Is that correct?

tcapirchio [11:17 AM] 
> I always thought of OnRack as a manager of the underlying machines and not as a proxy to the underlying machines.  As a manager, the higher level software doesn't have to be aware of all the individual nodes and whether or not they are physical servers or logical services that have been composed from a composable infrastructure.

[11:19] 
> There are two layers here using Redfish - one for OnRack NB and one for node NB

[11:19] 
> I was treating them separately

joseph.heck [11:20 AM] 
> So the concept of any explicit calls to an individual machine should be downplayed? Along with user management there? Apply the concept of the AuthenticationService to “Redfish on OnRack” as being the authentication to OnRack specifically?

tcapirchio [11:27 AM] 
> Yes. When the managed node is registered (not sure if this is the correct terminology), the BMC uname/pword would be configured so OnRack can talk to the managed node. If a higher level software wants to get information from a server (e.g. FRU Data), it wouldn't go directly to the server by proxying through OnRack, it would make the request to OnRack. OnRack would then determine if it had the data or needed to refresh the data and then supply it back to the calling function.

joseph.heck [11:31 AM] 
> Thanks. In light of that, how do you want to handle (or do we just not expose) operations like setting username/password configurations on the underlying compute servers being managed?

[11:31] 
> Leave that to workflow style API invocations when it’s needed, since Redfish doesn’t otherwise support it?

brianparry [11:40 AM] 
> @tcapirchio: Thanks for the clarification.  That's basically the way things work today.  Do we have any concerns about the use of reversible encryption for storing node credentials?

[11:42] 
> Also, on the general topic of AuthN/AuthZ, do we have any requirements around what auth services we might want to use (e.g. LDAP, CAS, Oauth2)?  Do we have a requirement to support user management, roles and privileges?

joseph.heck [11:43 AM] 
> FWIW: The redfish spec doesn’t define anything other than a flat authZ space - authenticate and you can do it all

brianparry [11:53 AM] 
> @joseph.heck: Section 9.3.8 (privilege model / Authorization) expands on the authZ space, but isn't clear on whether this is required to be redfish compliant.  Redfish aside, I'm curious if we have requirements around roles and authorization for any of our APIs.

joseph.heck [11:55 AM] 
> What @tcapirchio has put up there previously has been around two roles: “read-only” vs “do things” without any deeper granularity of roles as applied to the other APIs

[11:57] 
> initial OnRack implementation was flatter than even the roles listed in 9.3.8 - basically merged Operator and Administrator previously.

brianparry [11:58 AM] 
> Okay.  I'd think we'd want an additional 'admin' role that would allow user management and operations on other users' sessions. (edited)

tcapirchio [6:01 PM] 
> @joseph.heck: In response to your question about how to handle setting username/password on underlying compute servers... we need that support as well. Here's a good use case I heard a while back... if someone who holds the username/password to all the servers in a data center is fired, the new admin may want to change the admin password on all the managed servers. This would be a good workflow to run through all the servers and set the new password.

joseph.heck [6:10 PM] 
> it backtracks a bit on what you were saying. We can support it, but not also then abide by a redfish 1.0 spec, since you just told Brian and team that all the AccountService pieces should be oriented towards the instance of OnRack/RackHD, and not specific to the compute nodes themselves. We can easily enable that kind of use case functionality in a workflow, so it’s not impossible in any way, it’s a question of how you want to apply a protocol meant to represent a single machine to a collection of them.

[6:12] 
> @tcapirchio: are you reconsidering where you want us to apply the Redfish protocol, or are you saying that we should support resetting users/passwords in BMCs (via IPMI or redfish or whatever) outside of the mechanisms that a stock Redfish 1.0 protocol would enable?

[6:13] 
> ^^ i.e. we can easily still support this kind of thing with a workflow invocation, but it wouldn’t really match the concept of AccountService if we’re having AccountService apply to the RackHD/OnRack instance