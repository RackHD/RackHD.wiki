# CentOS based packages and installation

## Background

This proposal originated from discussions with DataDomain group wanting to use RackHD to help facilitate FW updates and monitor server telemetry data.  Our typical use case has been running RackHD services on Ubuntu and installing with debian packaging.  However, the servers and VMs in the Data Domain environment are typically running CentOS.  We are beginning the work of getting the services and other software (i.e. Mongo/RabbitMQ) running in CentOS and wanted to capture it in this proposal.  Once the environment is set up, we will begin testing first in Virtualbox environment with a CentOS VM and then expand out to test on physical HW in the Data Domain labs.  For now, we are installing the RackHD services from source but this proposal would secondarily include the work to build rpm packages and upload to bintray.

## Goals

* Successfully install and bring up services and other supporting software in the CentOS environment
* Prove success with testing including:
    * Test locally on development laptop in Virtualbox environment with CentOS imaged VM and virtual compute nodes
    * Test in the Data Domain labs with their CentOS server/VM and connect to real compute/switch nodes
* Once proven successful, create detailed documentation with procedures of how to install and run
* Build rpm packages and upload to bintray
    * Update many supporting build scripts currently focused on debian support to also support rpm packaging
    * Once rpm support is in place, create/update scripts to push to bintray along with debians

## Benefits

* This will provide support for Data Domain purposes and will facilitate them and potential use of RackHD
* There are likely other customers in similar situation where rpm based packaging and CentOS or some other RedHat/SUSE  variant would be useful

## Dependency

## API

## Discussion
https://groups.google.com/forum/?hl=en#!topic/rackhd/M-emYmiAueU