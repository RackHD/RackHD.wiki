# static file service

## Background

Currently RackHD on-http service handles both REST API request and static file request (profiles, OS bootstrap files, etc.)  Some performance bottleneck was found due to this during RackHD at scale testing, for example, bootstrapping 48 vNodes. Separating static file service is expected to (1) decrease REST API response latency in heavy file transfer scene (2) Provide flexible deployment solution to handle at scale use cases while still meet SLA.

## Goals

* Separate static file service from RackHD API service, which could be served by RackHD or other popular http servers
* Allow static file service to work in following work modes and the work mode is configurable
  * Combine mode:  static file service and API service handled by same end point
  * Single host mode: static file service and API service is separated and locates in same OS host
  * Cluster mode: static file service and API service is separated and deployed across hosts

## Dependency

## API

## Discussion
