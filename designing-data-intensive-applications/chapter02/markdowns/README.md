# Chapter 02 - Defining Non-functional Requirements

f you are building an application, you will be driven by a list of requirements. Most likely at the top of your list is the functionality that the application must offer: what screens and buttons you need, and what each operation is supposed to do in order to fulfill the purpose of your software. These are functional requirements. Additionally, there are non-functional requirements. These requirements might not be explicitly written down because they may seem somewhat obvious, but they are just as important as the app's functionality.

## Describing Performance

Most discussions of software performance consider two main types of metrics:

1. **Response Time** - The elapsed time from when a user makes a request until they receive the response. The unit of measurement is time (seconds, milliseconds, or microseconds).
2. **Throughput** - The number of requests per second or the data volume per second that the system processes. For a given allocation of hardware resources, there is a maximum throughput that can be sustained.

Response time and throughput are often related. A service has a low response time when throughput is low, but response time increases as load increases. This is due to queuing. When a request arrives on a highly loaded system, the CPU is likely already in the process of handling an earlier request; therefore, the incoming request needs to wait until the earlier request has been completed. As throughput approaches the maximum that the hardware can handle, queueing delays increase sharply.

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