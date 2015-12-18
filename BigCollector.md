##                                Big Collector
This is a snowplow fork to customize the Scala collector 
The Scala collector is able to :
* Work in both HTTP and HTTPS in a stand alone mode (Without LoadBalancer): All SSL configurations are writen in a the global configuration file

	
* Redirect requests to an ID-matching plateform as AppNexus, make some matching id, and flush a buffer to a Kinesis Stream.

 All must be found in the global configuration file


### 1. Deploying the Collector :
The CollectorLaunch folder contains many scripts in order to avoid some dynamic configurations such as ip adress and certificate path.
So, clone the project, and extract all files in the CollectorLaunch folder, on the root.

### 2. Configuration : 
In this collector we've added two principal features :
* #####Working in both HTTP/HTTPS :
As a default behavior, this collector works in a http mode. To enable https we must provide one file and 3 options : 
     * A certificate file in a JKS (Java-Key-Store) format (we can test by creating a self-signed certificate)
     * A path to the JKS 
     * The password of the JKS  




* Making id-matching

 
