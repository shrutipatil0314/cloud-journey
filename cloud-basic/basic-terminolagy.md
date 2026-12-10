## basic terminology ##

** Distributed Systems **

A distributed system is a group of independent machines that communicate over a network and 
work together as one system. Most cloud services are built this way, from load-balanced servers
to replicated databases.



** On-Premises **

On-premises infrastructure means owning and operating physical servers in your own data center 
or server room

** Cloud **

Cloud infrastructure means renting virtualized resources from a provider who manages the physical layer

The trade-off is control versus convenience: on-premises gives full hardware control and 
predictable costs at scale, while cloud offers speed, elasticity, and lower upfront investment.

** Region **

A region is a geographic area where a cloud provider operates one or more data centers, 
such as us-east-1 or europe-west1

** Availability Zone **

Within a region, availability zones are physically separate data centers connected by low-latency links.
Distributing workloads across availability zones protects against single data center failures without 
the latency of cross-region replication.

** Instance **

An instance is a single virtual server running in the cloud. You choose its size (CPU, memory, storage)

** Cluster **

A cluster is a group of servers (or instances) that work together as a single system. 
Clusters are used to distribute workloads, provide redundancy, and scale horizontally. 
Kubernetes clusters, database clusters, and Hadoop clusters are common examples in cloud environments.
 
** Workload **

A workload is any application, service, or process running on cloud infrastructure. 
The term is used to describe what you are running without specifying 
how: a web application, a batch job, a machine learning training run, 
and a real-time data pipeline are all workloads

** Multi-Tenancy **

Multi-tenancy means multiple customers share the same physical infrastructure, 
with each customer's data and workloads isolated from the others

** Elasticity **

Cloud elasticity adapts infrastructure in real time to match your actual workload demands.

** Scalability **

Scalability is the capacity of a system to handle growing demand

** Provisioning **

Cloud provisioning is the process of deploying the cloud infrastructure resources 
that your apps depend on.

** Latency **

Latency is the time it takes for a single request to travel from sender to receiver and back. 

** Throughput **

Throughput is the amount of data or number of requests a system can handle per unit of time. 
 
** Endpoint **

An endpoint is a URL or network address where a service can be reached.

** SLA **

An SLA (Service Level Agreement) is a contract between a cloud provider and a customer 
that defines the expected level of service, typically expressed as an uptime percentage

