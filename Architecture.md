# High Level Architecture
While appearing to be comprised of three components, dns_docker should be more accurately described as being comprised of *four* components:
* Network and Host Integration for Scalability
* PowerDNS dnsdist
* NLnet Labs nsd
* NLnet Labs unbound

In essence, dns_docker is designed around the concept of deploying lots of efficient, itty bitty servers that can respond very quickly and be very resilient. 

## Standalone AND Cluster, not Standalone vs. Cluster
It is important to understand that Standalone and Cluster are not mutually exclusive in dns_docker; all servers are *both* Standalone and Cluster at the same time. If a server is completely disconnected from a cluster, *it will continue to function normally.* Similarly, a server does not necessarily need to be part of a Cluster to be used by a Cluster.

# Fundamentals
## Hardware Design Concepts
dns_docker targets a very wide range of hardware, from low-end embedded ARM systems with 512MB of RAM to 128-thread 2TB behemoths. However, it does not scale linearly *by design*. This is because everything has been built to extract the maximum possible performance out of the smallest reasonable footprint. 

For example: a number of low cost RPi3s can serve hundreds of clients reliably despite their pint-size power. Similarly, giving a dual socket Threadripper all of dns_docker is going to give you very poor results. Too much memory to cache effectively, far more bandwidth than it will ever need; but it will slot in nicely as a cute little VM with just 2GB of RAM and 2 threads of resources to serve all the other virtual workloads on that same box.

This isn't "get DNS to the people, democratize it now!" This is "DNS is a fundamental control plane of the modern internet and we need solutions to move forward that aren't a $85,000 appliance that thinks 'storing it on SSDs with really long TTL makes it the best cache in the world.' The future **cannot** be a tiny handful of massively wealthy companies that only got that way through friends, hiring more of their friends, to try and seize control of the Internet.

We need solutions that go back to the basics and move them forward in a recognizable and responsible manner. Emphasis on **forward**. 
## Software Design Concepts
We never once considered 'new' software for this project aside from dnsdist (which isn't really new.) It was decided from the first day that we would leverage mature, proven, tested software that the Internet already relies on. Using those advantages to reduce our security and vulnerability risks, and ensure access to decades of expertise from the people who wrote the standards.

And rather than go with the 'most popular' we went with 'best in class.' A fundamental weakness of the Internet is that the majority of DNS servers run either ISC bind (which is fine!) or Windows DNS (less fine.) So a vulnerability in bind has much wider reaching implications. In contrast, nsd is trusted to be the alternative to bind for `root-servers.net`, literally the most important servers in the world. No other software has that distinction currently (though Knot is trying.)

# Implementation
Implementation is ultimately multiple layers, at the same time, to confuse you. 
```
1. Host and Network Integration             <------+
2. Response and Load Balancing (dnsdist)    <------+  <---------------+
3. Authoritative Responses and Critical Resources (nsd)          <----+ <<<--+
4. General DNS lookups including recursion and caching (unbound) <----+ >>>--+
```

<illustration of how a query is handled including how unbound goes to nsd before recursing>