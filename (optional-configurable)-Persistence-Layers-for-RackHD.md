# (optional/configurable) Persistence Layers for RackHD

## Background

RackHD currently supports MongoDB as a persistent data store.  Ongoing discussions in the various channels have indicated the need to support alternative backends that include PostgreSQL, Cassandra, Redis, and MySQL.  This proposal will include the work to support those four particular persistence layers, but not preclude support for other persistence layers.

## Goals/Success Criteria

 - Add postgreSQL support, including support for workflow store. 
   - Workflow store support will require updates to how the RackHD pollers were designed.  Any poller refactoring required to complete this feature will be tracked as part of this feature (ie, contained in the same epic).
 - Modify models to work with postgreSQL and add optional per-model configuration to specify what database the models reside in.  
 - Add Cassandra support, including support for workflow store. 
   - Workflow store support will require updates to how the RackHD pollers were designed.  Any poller refactoring required to complete this feature will be tracked as part of this feature (ie, contained in the same epic).
 - Modify models to work with Cassandra and add optional per-model configuration to specify what database the models reside in. 
 - Add Redis support, including support for workflow store. 
   - Workflow store support will require updates to how the RackHD pollers were designed.  Any poller refactoring  required to complete this feature will be tracked as part of this feature (ie, contained in the same epic).
 - Modify models to work with Redis and add optional per-model configuration to specify what database the models reside in.
 - Add MySQL support, including support for workflow store. 
   - Workflow store support will require updates to how the RackHD pollers were designed.  Any poller refactoring  required to complete this feature will be tracked as part of this feature (ie, contained in the same epic).
 - Modify models to work with MySQL and add optional per-model configuration to specify what database the models reside in.
 - Regression tests are created to run functional test with the various persistence layers (Postgres, Cassandra, Redis, and MySQL).
 - Examples are published on how to change between persistence layers, default will remain MongoDB.
 - Updates that describe this feature and how to use it are published in the RackHD User’s Guide.


## API
