# Passively add/remove a rack node

## Background

The goal here is to add the ability to manually create and remove a node of type "rack" in the system. Currently there is no support to create a rack node in the system, whether it be through automated or manual means.  Once this feature is ready, there is other work that will be a follow on that will allow relationships to be established.

## Goals

* Ability to create a new rack node manually through a 2.0 API. The new node should be uniquely identified in the database through an ObjectID and should be of type “rack”. The API should be able to take parameters to further identify the rack (i.e. “identifiers” field) as well as a field (i.e “encloses”) which lists the nodes contained within
* Ability to delete a rack node manually through a 2.0 API

## Dependency

## API

## Discussion