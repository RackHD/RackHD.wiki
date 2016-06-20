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
* The 1.1 API will no longer allow creating or modifying OBM resources.  OBMs can be added as shown above or modified using PATCH /api/2.0/obms/:identifier.
* OBMs can still be displayed by the 1.1 API using GET /api/1.1/nodes and GET /api/1.1/nodes/:identifier/obm.
```
GET /api/1.1/nodes/:identifier
{
  "obms": [
    {
      "node": "5743613660707647ab1c7d90",
      "service": "ipmi-obm-service",
      "config": {
        "host": "172.31.128.155",
        "user": "admin"
      },
      "createdAt": "2016-06-15T22:33:27.073Z",
      "updatedAt": "2016-06-15T22:33:27.073Z",
      "id": "5761d7b72d69b321bb2fcc42"
    },
    {
      "node": "5743613660707647ab1c7d90",
      "service": "snmp-obm-service",
      "config": {},
      "createdAt": "2016-06-15T23:52:13.014Z",
      "updatedAt": "2016-06-15T23:52:13.014Z",
      "id": "5761ea2da3581f53c740eb3e"
    }
  ],
  "workflows": [],
  "catalogs": [],
  "autoDiscover": false,
  "createdAt": "2016-05-23T19:59:50.350Z",
  "extraProperty": 30000,
  "identifiers": [
    "52:54:be:ef:56:3f"
  ],
  "name": "52:54:be:ef:56:3f",
  "relations": [
    {
      "relationType": "enclosedBy",
      "targets": [
        "574361818923d36babe139f7"
      ]
    }
  ],
  "sku": null,
  "tags": [],
  "type": "compute",
  "updatedAt": "2016-06-14T19:51:31.063Z",
  "id": "5743613660707647ab1c7d90"
}
```
```
GET /api/1.1/nodes/:identifier/obm
[
  {
    "node": "5743613660707647ab1c7d90",
    "service": "ipmi-obm-service",
    "config": {
      "host": "172.31.128.155",
      "user": "admin",
      "password": "REDACTED"
    },
    "createdAt": "2016-06-15T22:33:27.073Z",
    "updatedAt": "2016-06-15T22:33:27.073Z",
    "id": "5761d7b72d69b321bb2fcc42"
  },
  {
    "node": "5743613660707647ab1c7d90",
    "service": "snmp-obm-service",
    "config": {
      "password": "REDACTED"
    },
    "createdAt": "2016-06-15T23:52:13.014Z",
    "updatedAt": "2016-06-15T23:52:13.014Z",
    "id": "5761ea2da3581f53c740eb3e"
  }
]
```

The following routes have been added to the 2.0 API to allow listing, creation and modification of the OBMs collection.
- PUT /api/2.0/obms: Creates or updates an OBM resource
- GET /api/2.0/obms: Gets all OBM resources.
- GET /api/2.0/obms/:identifier: Gets a specific OBM resource.
- PATCH /api/2.0/obms/:identifier: Modifies a specific OBM resource.