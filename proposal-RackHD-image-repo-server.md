# RackHD image/repo server

## Background

RackHD is able to support bootstrap for a couple of Oses.  But to create an OS repo as a first step for OS bootstrap is still cumbersome to user, for example, use proxy or not, ISO mount or file server.  The image server is an entity/concept to create repos and manage content, but also provide consistent interface (API & operation mode) externally.  So that it could simply customer to use OS bootstrap feature and other image related use cases (ex: FW upgrade) in the future.

## Goals

* Create new RackHD API to operate image server (create/delete/update)
* The image server could support to
  * Create image repo from content on another server such as mirror you maintain (URL)
  * Create image repo from ISO and servers their content (ISO)
  * Create stub directory that you can manually fill with content (STUB)
* The image server could cooperate with OS bootstrap feature and bring convenience

## Dependency

## API

## Discussion
