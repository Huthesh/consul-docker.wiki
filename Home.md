#Consul-docker end to end orchestration 

This wiki explains about setting up end to end docker deployment, including service discovery, HAProxy load balancing, Distributed configuration store using consul.

Follow these steps:      
#####1. Run  consul server container
```
 docker run --rm --net=host  -h node \
 	-p 8500:8500 -p 53:8600/tcp -p 53:8600/udp \
  	consul agent -server \
  	-bind=<external IP address>  \
  	-client=<Client IP Address> -bootstrap -ui
```
If the container is started successfully we should be able to access Consul dashboard @ http://\<Client IP Address\>:8500/ and "dig @\<external IP address\> -p 8600 consul.service.consul" should display the DNS information
+ Consul should run in host network mode.     
+ consul agent -server will start the Consul in server mode       
+ -bind=<External IP address> IP Address used for Consul Cluster     
+ -client=<Client IP Address> Expose Consul interfaces on this IP address. You can access dash board http://\<Client IP Address\>:8500/    
+ -bootstrap : To run the server in leaser mode. Only one Server in cluster can run in this mode   
+ -ui : Enables Consul dashboard. Otherwise Consul Dash board will not be available    





