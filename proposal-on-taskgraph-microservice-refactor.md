# on-taskgraph Microservice Refactoring

- (ORFS-XXX)

## Background

Recent topics of discussion in various channels have identified areas of improvement to the current RackHD microservices architecture with respect to the workflow engine. This proposal intends to compile a collection of those discussions and migrate the RackHD Workflow Engine (on-taskgraph) to a microcservice capable of running as an independent process.  This proposal also takes into account recent RackHD benchmark data collection efforts where mongo DB resource constraints and scalability concerns were identified in the Workflow Engine(referencing stories: https://www.pivotaltracker.com/story/show/126316405 and https://www.pivotaltracker.com/story/show/126316393) 

Efforts developed as part of this feature will specifically focus on moving on-taskgraph to a completely independently running process.  This includes eliminating the on-http dependency on the workflow persistent storage and moving on-taskgraph microservice dependencies (models, workflow store, messenger service ) out of on-core and in to on-taskgraph.  Future follow-on work, outside the scope of this proposal, will include efforts to move on-dhcp-proxy, on-tftp, and on-syslog in to independently running microservices.  Also considered future work will be the potential for breaking on-http in to multiple microservices for service aggregation and inventory. 

The on-taskgraph microservice, will expose:
- a REST interface with input validation, versioning , and associated documentation.  This API is considered ease of use from a user interface perspective. 
- an RPC interface acting as the microservices’ API entry point with the required protocol buffers documentation.  This is considered ease of use from a microservice-microservice communication perspective. 
  - RPC will be introduced as a CPU and bandwidth efficient way to handle microservice communication, addressing current concerns with persistent backend resource constraints and scalability. 


## Goals
- Make on-taskgraph its own independently running microservice 
  - All functionality not required as part of on-taskgraph will be removed; only microservice specific functionality will remain in the re-architected on-taskgraph microservice.  
    - The on-taskgraph microservice will be responsible for:
      - Managing its own data model to a persistent backend, static files, and libraries
      - Managing all its messenger events and notifications over amqp.  
    - On-http will be a service registry (entry point for all APIs)
- Introduce https://www.consul.io/ for microservice discovery and microservice registration
    - Leverage consul as an existing and well established open source technology for miscroservice discovery and microservice registration.  Consul makes it simple for a microservice to register itself and to discover other microservices on a network via a REST interface.
      - The specific goal will be to develop support in on-taskgraph to start up as an independently running microcervice and register itself with the Consul cluster. 
      - Consul provides an Access Control List that will be used to control access to data and APIs, relying on tokens to which rules can be applied
      - Future efforts will include adding additional RackHD microservices in to the Consul cluster.  
- Microservice Interfaces
  - For on-taskgraph, develop a REST interface with input validation, versioning, and associated documentation.  
  - For on-taskgraph, develop an RPC interface acting as the microservices’ API entry point with the required protocol buffers documentation.  
      - gRPC will replace AMQP as the RPC interface.  gRPC will be used as it is considered the most CPU and bandwidth efficient way to handle microservice communication @scale and is primarily targeted at microservices. 
      - It has a large variety of supported client and server libraries that can be generated in 10 languages (http://www.grpc.io/about/#osp). 
      - gRPC supports encryption and authentication mechanisms, where other protocols either don’t support or have a higher complexity level to support. (http://www.grpc.io/docs/guides/auth.html )
      - gRPC appears to be what the community has seemed most interested in based on email and slack discussions. 
- Workflow Engine Benchmark profiling
  - Profile these architectural changes and compare to the initial benchmark stories: https://www.pivotaltracker.com/story/show/126316405 and https://www.pivotaltracker.com/story/show/126316393)
- Feature Testing
  - Current RackHD Continuous Integration tests are migrated to support this new microservice architecture such that on-taskgraph is independently tested.
      - RackHD Continuous Integration tests are added for testing any new REST or RPC APIs
      - RackHD Continuous Integration tests are added for testing gRPC 

