# long-running task progress notification

## Background

Some of RackHD tasks require long time to execute such as OS bootstrap, security erase.  But there is no progress notification mechanism existed for these long run tasks, so that user can only actively poll task graph to get a little status information.  We need to provide some notification mechanism for long-run task to get better user experience.

## Goals

* Design node notification mechanism in RackHD which can be used for long-run task progress
* Implement task progress notification for OS bootstrap feature
* Implement task progress notification for Security Erase feature

## Dependency

## API

## Discussion
