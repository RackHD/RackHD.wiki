Cisco UCS Manager Service

RI-83 https://rackhd.atlassian.net/browse/RI-83

Background:

This proposal is for creating a service for RackHD to allow it to discover and control servers connected to a Cisco UCS manager.  See RI-83 https://rackhd.atlassian.net/browse/RI-83 for more information on Cisco USC Manger.  

This new service will run on a RackHD system and interface to a Cisco USC Manager via the Cisco UCS Manager XML Api.  It will then convert the XML data into a useable form for RackHD and provide it to RackHD via a REST interface.  
Goals:	

* Create an independent microservice to communicate with a Cisco USC manger.  
  * This microservice will be responsible for communicating with a Cisco UCS manger via the CISCO UCS Manager XML API.
  * Provide a REST interface for RackHD to process the required Cisco UCS Manager data.  
* Create RackHD REST jobs to interface with the new UCS microservice
  * Create RackHD jobs that allow discovery and cataloging of Cisco USC rack mount and blade servers.  
  * Create RackHD jobs that allow power management of UCS servers.  



