# Redfish 1.0 Support

(from ORFS-165)

## STATUS: COMPLETED

## Background

Identify the most critical Redfish 1.0 Compliant APIs and develop the support for them in RackHD


## Goals

- Build up the Framework in order to support the Redfish 1.0 Compliant APIs in RackHD
  - Develop support for the framework to manage json rendering
  - Develop support for validation against the schema
  - Develop support for api routing (swagger)
- Develop the Redfish 1.0 Compliant APIs in RackHD: /Systems, /Chassis, /TaskService
- Develop Action URL to perform OS Load
- Develop support to query /Chassis by Chassis Serial Number
- Create JSON overlays for adding or modifying OEM sections to the schema
- Create a Secure Swagger UI
  - Adding Server side Authentication and supplying client side tokens
  - Generate client side token
- Functional Tests created for 1.0 API Endpont validation and passing in Continuous Integration. 


## API
