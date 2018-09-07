
# Discovery Service
We use Netflix-Eureka as a service discovery tool.Eureka server is nothing but a service discovery pattern implementation, where every Microservice is registered and client Microservice looks up Eureka server to get a dependent Microservice to get the job done.
Eureka Server is a Netflix OSS  product and Spring cloud offers the declarative way to register and invoke service by Java annotation.(@EnableEurekaServer).
Every registered client uses the following java annotations (@EnableEurekaClient).
This service also represents the health of the microservices.
Eureka server recognizes a few status’ — UP, DOWN, STARTING, OUT_OF_SERVICE and UNKNOWN.

## About Netflix-Eureka
Eureka is a REST (Representational State Transfer) based service that is primarily used in the AWS cloud for locating services for the purpose of load balancing and failover of middle-tier servers. 
We call this service, the Eureka Server. Eureka also comes with a Java-based client component,the Eureka Client, which makes interactions with the service much easier.
The client also has a built-in load balancer that does basic round-robin load balancing. 
At Netflix, a much more sophisticated load balancer wraps Eureka to provide weighted load balancing based on several factors like traffic, resource usage, error conditions etc to provide superior resiliency.

![Discovery-service](https://github.com/Rajashree-gano/TLDM-Images/blob/master/Screenshot%20from%202018-09-07%2010-07-04.png)



