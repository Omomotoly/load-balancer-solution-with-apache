# SIDE SELF STUDY

## Load Balancing Concepts and the Difference Between L4 Network Load Balancing and L7 Application Load Balancing

### Introduction

As part of my self-study, I researched load balancing and how it is used to distribute traffic across multiple servers. I learned that load balancing is an important part of building applications that can handle many users without putting too much pressure on a single server.

In a simple setup, a client sends a request directly to one server. If many clients are sending requests at the same time, that server can become overloaded. Load balancing helps solve this problem by placing a load balancer in front of multiple servers and distributing incoming requests among them.

This means that instead of all users depending on one server, the workload can be shared among several servers.

### What is Load Balancing?

Load balancing is the process of distributing incoming network or application traffic across multiple servers or resources.

For example, if there are three web servers running the same website, instead of sending every request to only one server, a load balancer can distribute the requests among the three servers.

A simple representation would be:

Client — Load Balancer — Web Server 1 Web Server 2 Web Server 3

The main purpose is to prevent one server from receiving too much traffic while the other servers are sitting idle.

### Why is Load Balancing Important?

I found that load balancing is useful for several reasons.

- First, it improves performance. When traffic is shared among multiple servers, each server has less work to handle.

- Second, it improves availability. If one server fails, other servers can continue serving users.

- Third, it makes it easier to scale an application. When traffic increases, more servers can be added behind the load balancer.

- Fourth, it can help prevent a single server from becoming a bottleneck.

For example, if one web server can comfortably handle 1,000 requests but the application receives 3,000 requests, using three servers can allow the workload to be distributed instead of forcing one server to handle everything.

### Common Load Balancing Concepts

During my research, I came across different concepts and techniques used in load balancing.

**a. Round Robin**

Round Robin is one of the simplest load balancing methods. Requests are distributed between servers in a rotating order.

For example:

Request 1 — Server 1 Request 2 — Server 2 Request 3 — Server 3 Request 4 — Server 1 Request 5 — Server 2

This works well when the servers have similar capacity and the requests require roughly similar amounts of resources.

**b. Weighted Round Robin**

Weighted Round Robin is similar to Round Robin, but some servers are given more weight than others.

For example, if Server 1 is more powerful than Server 2, Server 1 can be given a higher weight. It will therefore receive more traffic.

This is useful when the servers do not have the same processing capacity.

**c. Least Connections**

With Least Connections, the load balancer sends a new request to the server that currently has the fewest active connections.

For example, if Server 1 has 20 connections, Server 2 has 10 connections, and Server 3 has 15 connections, the next connection may be sent to Server 2.

This can be useful when connections take different amounts of time to complete.

**d. Health Checks**

Health checks are another important part of load balancing. The load balancer regularly checks whether the backend servers are working properly.

If a server stops responding or becomes unhealthy, the load balancer can temporarily remove it from the pool of available servers.

For example:

Client — Load Balancer — Server 1 (Healthy) Server 2 (Healthy) Server 3 (Unhealthy)

In this situation, new requests would normally be sent only to Server 1 and Server 2.

**e. Session Persistence**
Session persistence, sometimes called sticky sessions, means that requests from the same client can continue going to the same backend server.

This can be useful for applications where the user's session information is stored locally on a particular server.

However, relying heavily on sticky sessions can reduce some of the flexibility of load balancing because traffic cannot always be freely distributed among all servers.

### Layer 4 (L4) Network Load Balancing

Layer 4 load balancing operates at the Transport Layer of the OSI model.

It mainly works with information such as IP addresses and TCP or UDP ports.

For example, an L4 load balancer can look at:

Source IP address Destination IP address Source port Destination port TCP or UDP protocol

It does not normally need to understand the actual application data being transmitted.

For example, if a client connects to a particular IP address and port, an L4 load balancer can use that connection information to determine where to send the traffic.

The important thing I learned about L4 load balancing is that it is concerned mainly with the network connection rather than the actual content of the request.

### Layer 7 (L7) Application Load Balancing

Layer 7 load balancing operates at the Application Layer of the OSI model.

Unlike L4, an L7 load balancer can understand application-level information, especially HTTP and HTTPS requests.

It can make routing decisions based on information such as:

URL path HTTP method host name HTTP headers Cookies sometimes other application-level information

For example, suppose an application has different services for different URL paths. Requests for /api can be sent to API servers, while requests for /images can be sent to image servers.

The process can be represented as:

Client — L7 Load Balancer — API Server

Client — L7 Load Balancer — Image Server

This makes L7 load balancing more intelligent because it can make decisions based on what the user is actually requesting.

### Difference Between L4 and L7 Load Balancing

The major difference between L4 and L7 load balancing is the layer at which they operate and the type of information they use when making routing decisions.

L4 operates at the Transport Layer and mainly uses IP addresses and ports. L7 operates at the Application Layer and can examine application-level information such as HTTP requests, URLs, headers, and cookies.

L4 is generally simpler because it does not need to inspect the application content. It can therefore have lower processing overhead.

L7 provides more control because it understands the application traffic. For example, it can send requests for /api to one group of servers and requests for /static to another group.

A simple way to understand the difference is:

L4 Load Balancer — makes routing decisions mainly using IP addresses, ports, and connection information.

L7 Load Balancer — makes routing decisions using application information such as URLs, hostnames, headers, cookies, and HTTP methods.

### L4 versus L7 Comparison

**L4 Load Balancing:**

Operates at the Transport Layer.
Uses IP addresses and TCP/UDP ports.
Does not normally inspect HTTP content.
Generally has lower processing overhead.
Can handle TCP and UDP traffic.
Makes routing decisions based mainly on connection information.

**L7 Load Balancing:**

Operates at the Application Layer.
Understands application protocols such as HTTP/HTTPS.
Can inspect URLs, headers, cookies, and HTTP methods.
Provides more advanced routing options.
Can route traffic based on application requirements.
Usually requires more processing than L4.

### When Would I Use L4 or L7?

From my understanding, the choice depends on what the application needs.

L4 can be suitable when the main requirement is simply to distribute network connections across several servers. It is also useful for applications that are not necessarily HTTP-based, since it can work with TCP and UDP traffic.

L7 is more suitable for web applications where routing decisions need to be based on HTTP information.

For example, if I have three web servers running the same website, L4 can distribute the incoming connections among them without needing to understand the website requests.

But if I have different backend services and I want requests for /api to go to an API server while requests for /images go to an image server, L7 would be more appropriate because it can inspect the HTTP request.

### Advantages of Load Balancing

Some of the major advantages I learned include:

Better distribution of traffic.
Improved application performance.
Higher availability.
Reduced risk of one server becoming overloaded.
Easier horizontal scaling.
Ability to remove unhealthy servers from service.
Better use of available server resources.

Load balancing is therefore not only about sharing traffic. It also plays an important role in keeping applications available and making them easier to scale.

### Conclusion

From this self-study, I learned that load balancing is a way of distributing traffic across multiple servers instead of depending on a single server. It helps improve performance, availability, and scalability.

I also learned that L4 and L7 load balancing are different mainly because they operate at different layers and use different information to make routing decisions.

L4 works at the Transport Layer and mainly deals with IP addresses, ports, and network connections. L7 works at the Application Layer and can understand application-level information such as HTTP requests, URLs, headers, and cookies.

In my own understanding, L4 can be thought of as making decisions based mainly on the connection, while L7 can make decisions based on what the application request is actually asking for.

This self-study has also helped me understand why load balancing is commonly used in web server environments where multiple backend servers need to work together to handle traffic efficiently.