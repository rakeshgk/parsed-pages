# Chapter 02 - Defining Non-functional Requirements

f you are building an application, you will be driven by a list of requirements. Most likely at the top of your list is the functionality that the application must offer: what screens and buttons you need, and what each operation is supposed to do in order to fulfill the purpose of your software. These are functional requirements. Additionally, there are non-functional requirements. These requirements might not be explicitly written down because they may seem somewhat obvious, but they are just as important as the app's functionality.

## Describing Performance

Most discussions of software performance consider two main types of metrics:

1. **Response Time** - The elapsed time from when a user makes a request until they receive the response. The unit of measurement is time (seconds, milliseconds, or microseconds).
2. **Throughput** - The number of requests per second or the data volume per second that the system processes. For a given allocation of hardware resources, there is a maximum throughput that can be sustained.

Response time and throughput are often related. A service has a low response time when throughput is low, but response time increases as load increases. This is due to **queuing**. When a request arrives on a highly loaded system, the CPU is likely already in the process of handling an earlier request; therefore, the incoming request needs to wait until the earlier request has been completed. As throughput approaches the maximum that the hardware can handle, queueing delays increase sharply.

![Response Time vs Throughput](../assets/ResponseTimeVsThroughput.png)

To avoid retries from overloading a service, you can increase and randomize the time between successive retries on the client side (**exponential backoff**). You can also use a **circuit breaker** to temporarily stop sending requests to a service that has returned errors or timed out recently. The server can also detect when it is approaching overload and start proactively rejecting requests (**load shedding**) or send back responses asking clients to slow down (**backpressure**). These are scenarios that can help when a system is suffering from a **retry storm**. When a system suffers from a retry storm, it can remain in an overloaded state until it is rebooted or otherwise reset. This situation is called a **metastable failure** and can cause serious outages in production systems.

In terms of performance metrics, response time is usually what users care about the most, whereas throughput determines the required computing resources and hence the cost of serving a particular workload.

### Latency and Response Times

Latency and response times are sometimes used interchangeably, but they mean different things:

1. The **response time** is what the client sees; it includes all delays incurred anywhere in the system.
2. The **service time** is the duration for which the service is actively processing the client's request.
3. **Queueing delays** can occur at several points in the flow. For example, after a request is received, it might need to wait until a CPU is available before it can be processed, or a response packet might need to be buffered before it is sent over the network.
4. **Latency** is a catch-all term for time during which a request is not actively processed (this time is considered latent).

![Response time, service time, network latency and queueing delays](../assets/ServiceProcessingTimes.png)

### Average, Median and Percentiles

Because response time varies from one request to the next, we need to think of it not as a single number, but as a distribution of values that we can measure.

The mean or average response time is computed by summing all the response times and dividing by the number of requests. The mean response time is useful for estimating throughput limits because it connects how long a single request ties up system resources to how many requests can move through per second. Faster average response times mean resources free up sooner to serve the next request. However, the mean is not a very good metric if you want to know your typical response time, because it doesn't tell you how many users actually experienced that delay.

Instead of using an average, it is always better to go with percentiles. If you take your list of response times and sort it from fastest to slowest, the median is the halfway point. The median is also known as the 50th percentile or p50. To figure out how bad your outliers are, you can look at higher percentiles like p95, p99, or p999 (the 99.9th percentile).

For example, if the 95th percentile response time is 1.5 seconds, that means 95 out of 100 requests take less than 1.5 seconds, and 5 out of 100 requests take 1.5 seconds or more. High response time percentiles, also known as tail latencies, are important because they directly affect users' experience of the service.

### Use of Response Time Metrics

Percentiles are often used in Service Level Objectives (SLOs) and Service Level Agreements (SLAs) as ways of defining the expected performance and availability of a service. For example, an SLO may set a target for a service to have a median response time of less than 200 ms, a 99th percentile under 1 second, and the goal that at least 99.9% of valid requests result in a non-error response. An SLA is a contract that specifies what happens if the SLO is not met. For example, customers are entitled to a refund.

## Reliability and Fault Tolerance

### Reliability

A software system is considered reliable if it continues to work correctly even when things go wrong.

### Fault vs. Failure

A **fault** occurs when a specific part of a system stops working correctly. For example, a single hard drive malfunctions, or a single machine crashes, or an external service that the system depends on experiences an outage.

A **failure** occurs when the system as a whole stops providing the required service to the user— in other words, it does not meet the SLO (Service Level Objective).

The distinction between a fault and a failure can be confusing because they are closely related concepts. For example, if a hard drive malfunctions, it is technically a *fault* of that component. However, if the system has multiple hard drives and is able to serve the request using a copy of the data stored on another drive, this does not result in a system failure. If that redundancy is missing, the fault escalates into a failure.

### Fault Tolerance

We call a system **fault tolerant** if it continues providing the required service to users despite certain faults occurring. If a system cannot tolerate a specific part from becoming faulty, we call that component a **Single Point of Failure (SPOF)**, because a fault in that part escalates and causes the failure of the entire system.

Fault tolerance is always limited to a certain number of specific types of faults. For example, a system might be able to tolerate a maximum of two hard drives failing simultaneously, or a maximum of one out of three nodes crashing. It would not make sense to tolerate any arbitrary number of faults; if all nodes crash, nothing can be done.

To make a system more robust, it makes sense to increase the frequency of faults by triggering them deliberately. This is called **Fault Injection**. **Chaos Engineering** is a discipline that aims to improve confidence in fault tolerance mechanisms through experiments, such as deliberately injecting faults.

Systems can fail either because of hardware or software faults:

1. **Hardware Faults**
    * Our first response to unreliable hardware is usually to add redundancy. This helps reduce the failure rate of the system.
    * Hardware redundancy increases the uptime of a single machine; however, using a distributed system has advantages, such as being able to tolerate a complete outage of one datacenter. For this reason, cloud systems tend to focus less on the reliability of individual machines and instead aim to make services highly available by tolerating faulty nodes at the software level.
    * Cloud providers use availability zones to identify which resources are physically co-located; resources in the same location are more likely to fail at the same time than geographically separated resources.

2. **Software Faults**
    * Software faults are highly correlated, because it is common for many nodes to run the same software and thus have the same bugs. They also tend to cause more system failures than uncorrelated hardware faults.
    * Software bugs can usually stay dormant for a long time until they are triggered by an unusual set of circumstances. This is because the software makes assumptions about its environment that are usually true.
    * The problem of systematic faults in software has no quick solution. Recommended best practices include thorough testing, ensuring process isolation, and measuring, monitoring, and analyzing system behavior in production.

## Scalability

Scalability is the term we use to describe a system's ability to cope with increased load. Discussing scalability means considering questions like these:

1. If the system grows in a particular way, what are our options for coping with the growth?
2. How can we add computing resources to handle the additional load?
3. Based on current growth projections, when will we hit the limits of our current architecture?

### Understanding Load 

You need a clear understanding of the current load on the system. Only then can you discuss growth questions. Often, this is a measure of throughput. For example, the number of requests per second, gigabytes of new data arriving per day, etc. Along with the average-case scenario, you might also want to consider the peak-case scenario. 

Once you understand the load on your system, you can investigate what happens when the load increases. You can look at it in two ways:

1. When you increase the load in a certain way and keep the system resources (CPUs, memory, network bandwidth, etc.) unchanged, how is the performance of your system affected?
2. When you increase the load in a certain way, how much do you need to increase the resources if you want to keep performance unchanged?

Usually, the goal is to keep the performance of the system within the requirements of the SLO while also minimizing the cost of running the system. If doubling the resources will enable you to handle twice the load while keeping performance the same, we say that you have linear scalability, and this is considered a good thing. Occasionally, it is possible to handle twice the load with less than double the resources because of economies of scale or a better distribution of peak load. More likely is it that the cost grows faster than linearly due to various inefficiencies.

### Shared-Memory, Shared-Disk, and Shared-Nothing Architectures

1. **Vertical Scaling / Scaling Up** - The simplest way of increasing the hardware resources of a service is to move it to a more powerful machine.
2. **Shared-Memory Architecture** - You can get parallelism on a single machine by using multiple processes or threads. All the threads belonging to the same process can access the same RAM, and hence this approach is also called a shared-memory architecture. The problem with a shared-memory approach is that the cost grows faster than linearly; a high-end machine with twice the hardware resources of a lower-spec machine typically costs significantly more than twice as much. And because of bottlenecks, that machine is unlikely to actually be able to handle twice the load.
3. **Shared-Disk Architecture** - Several machines with independent CPUs and RAM store data on an array of disks that is shared among machines which are connected via a fast network. Examples include Network Attached Storage (NAS) or Storage Area Networks (SAN).
4. **Shared-Nothing Architecture / Scaling Out** - Distributed in nature with multiple nodes. Each node has its own CPU, disk, and RAM. Any coordination between nodes is done at the software level via a conventional network. This approach has the potential to scale linearly. We can also adjust hardware resources as load increases or decreases. It can also help us achieve greater fault tolerance by distributing the system across multiple datacenters. The only downside with this approach is that the system now needs to support sharding and incurs all the complexity associated with distributed systems.

## Maintainability

Software should be designed with its maintenance in mind. When building software, make sure to consider:

1. **Operability** – Make it easy for organizations to keep the system running smoothly.
2. **Simplicity** – Make it easy for new engineers to understand the system by implementing it using well-understood, consistent patterns and structures, and avoiding unnecessary complexity. One of the best tools we have for managing complexity is abstraction. A good abstraction can hide a great deal of implementation detail behind a clean, simple-to-understand facade.
3. **Evolvability** – Make it easy for engineers to modify the system in the future, adapting it and extending it for unanticipated use cases as requirements change.
