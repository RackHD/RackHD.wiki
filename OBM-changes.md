# OBM model Changes

I want to make everyone aware of some upcoming changes to the handling of OBMs that will have an impact on existing installations.  We are changing OBMs from a resource embedded within the node model to a standalone model with its own set of API routes.

Impacts on existing installations.
* Any existing `obmSettings` applied to a node will be lost when upgrading to the new model unless they are migrated. **@dalebremner** has written a script to help with the migration which can be found here: https://gist.github.com/dalebremner/a04868e8c9ba9820a3d931432999342a.  To use it, you'll need to install the dependencies in package.json and run `node obmMigration.js`
* Alternatively OBMs can be added manually using the 2.0 API.  For example:
```
PUT /api/2.0/obms
{
  "node": "5743613660707647ab1c7d90",
  "service": "ipmi-obm-service",
  "config": {
    "host": "10.0.0.1",
    "user": "user"
    "password": "password"
  }
}
```

The following routes have been added to the 2.0 API to allow listing, creation and modification of the OBMs collection.
- PUT /api/2.0/obms: Creates or updates an OBM resource
- GET /api/2.0/obms: Gets all OBM resources.
- GET /api/2.0/obms/:identifier: Gets a specific OBM resource.
- PATCH /api/2.0/obms/:identifier: Modifies a specific OBM resource.