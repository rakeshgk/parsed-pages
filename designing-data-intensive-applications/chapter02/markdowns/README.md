# Chapter 02 - Defining Nonfunctional Requirements

If you are building an application, you will be driven by a list of requirements. At the top of your list is most likely the functionality that the application must offer : what screens and buttons you need, and what each oepration is supposed to do in order to fulfill the purpose of your software. These are functional requirements. In addition, you have nonfunctional requirements. These requirements might not be explicitly written down, because they may seem somewhat obvious, but they are just as important as the app's functionality.

## Describing Performance

Most discussions of software performance consider two main types of metric:

1. **Response Time** - The elapsed time from the moment when a user makes a request until they receive the requested answer. The unit of measurement is seconds (or milliseconds, or microseconds).
2. **Throughput** - The number of requests per second, or the data volume per second, that the system is processing. For a given allocation of hardware resources, there is a maximum throughput that can be handled. The unit of measurement is “somethings per second.”

Throughput and Response Times are often related. The service has a low response time when request throughput is low, but response time increases as load increases. This is because of queuing: when a request arrives on a highly loaded system, the CPU is likely already in the process of handling an earlier request, and therefore the incoming request needs to wait until the earlier request has been completed. As throughput approaches the maximum that the hardware can handle, queuing delays increase sharply.

If a system is close to overload, with throughput pushed close to the limit, it can sometimes enter a vicious cycle where it becomes less efficient and hence even more overloaded. Long queue of requests may cause client timeouts making them resend their requests. This causes the rate of requests to increase even further, making the problem worse—a retry storm. Even when the load is reduced again, such a system may remain in an overloaded state until it is rebooted or otherwise reset. This phenomenon is called a metastable failure, and it can cause serious outages in production systems. 

To avoid retries overloading a service, you can increase and randomize the time between successive retries on the client side (exponential backoff) and temporarily stop sending requests to a service that has returned errors or timed out recently (by using a circuit breaker or token bucket algorithm). The server can also detect when it is approaching overload and start proactively rejecting requests (load shedding) or send back responses asking clients to slow down (backpressure). 

### Latency vs Response Times

The response time is what the client sees; it includes all delays incurred anywhere in the system. Service Time is the duration for which the service is actively processing the client's request. Latency is a catchall term for the time during which a request is not actively being processed. The request is latent because if it experiencing queuing delays. 

Queueing delays often account for a large part of the variability in response times. As a server can process only a small number of things in parallel (limited, for example, by its number of CPU cores), it takes only a small number of slow requests to hold up the processing of subsequent requests—an effect known as head-of-line blocking. The queueing delay is not part of the service time, and for this reason it is important to measure response times on the client side.

### Average, Median and Percentiles

Because the response time varies from one request to the next, we need to think of it not as a single number, but as a distribution of values that we can measure. 

It’s common to report the average response time of a service (technically, the arithmetic mean, which you find by summing all the response times and dividing by the number of requests). The mean response time is useful for estimating throughput limits. However, the mean is not a very good metric if you want to know your “typical” response time, because it doesn’t tell you how many users actually experienced that delay.
