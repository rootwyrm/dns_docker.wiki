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

### Criticality of Randomness
"The generation of random numbers is too important to be left to chance." -Robert R. Coveyou

The critical nature of both the integrity and efficacy of the TRNG or pRNG on which dns_docker runs cannot be understated. Cryptographic functions MUST have sufficient randomness to ensure integrity. We use a lot of cryptographic functions. Because Linux has a weak pRNG, and the weakness is drastically amplified in virtualized environments, dns_docker **requires** you run [haveged](http://issihosts.com/haveged/) on the host if a true hRNG is not available. The RNG found on Intel CPUs should be considered a compromised source due to documented side-channel defects in the architecture *and is not sufficient* even when mixed with additional sources. 

**dns_docker tries to use ONLY blocking random (`/dev/random`) device for security and cryptographic functions including key and password generation. We are well aware that this can make starting slow and halt operations when the pool is depleted. We will not change it; this is for user safety.**

dns_docker operating in full cryptographic mode with both TLS and DoT serving can consume a tremendous amount of entropy when serving any significant number of clients (anything over 50 or so.) If you plan to do so, we recommend the addition of a hardware true RNG which can support at least 400kbps of randomness. These can be purchased in a variety of forms for as little as $40USD to $2,250+ units that make meaningless buzzword guarantees.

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

All queries enter `dnsdist` (port 53 udp/tcp, port 853 tls, port 80/443 DoH/DoT) which then parses and compares the query against it's currently loaded rule sets. The query is then handled based on the *first encountered rule.* So if your first user rule is `addAction(".", PoolAction("recursor"))` then *all* queries will go to the `recursor` pool, even if you have a more specific rule later in the set.

`dnsdist` can also rate-limit or spoof replies to queries rather than go to any of the pools; consult the [dnsdist documentation](https://dnsdist.org/) for more information on this. For any query that dnsdist itself does not or cannot respond to, you must have a corresponding action which forwards the query (including `EDNS0`, `COOKIE` and optionally `XPF` data) to a defined "server" or "pool." A "pool" is a group of servers defined by the `newServer()` statement.  

## Typical Query Flow
This terrible ASCII diagram is an attempt to actually show how a client's query works within dns_docker, in a simplified fashion, for a typical recursive query.
```
"IN A example.com ?" --> dnsdist +--> system rule: localroot --> no match
                                 +--> user rule: local_authoritative --> no match
                                 +--> user rule: local_recursor --> match "." --> cache --> unbound -----+
                                      +--- unbound <--- SOA . a.root-servers.net <-- nsd  <-- SOA . ? ---+
                                      +--> SOA example.com ? --> a.root-servers.net(SOA ns.example.com) ---+
                           +--- ns.example.com(IN A example.com 127.0.0.1) <-- unbound (ns.example.com) <--+
                           +--> unbound(reply) ---+
"IN A example.com 127.0.0.1" <======   dnsdist ---+                                                
```

This example shows how a recursive query is limited to asking `a.root-servers.net` for the `SOA`, looking up `ns.example.com`, then asking it directly for `IN A example.com`. Because of subnet minimization and rewrites, even `ns.example.com` which we queried directly will not be able to identify the specific system or person asking for the query. (Note that DNSSEC is used but not pictured here because then it would be completely unreadable.)

## Using DNSSEC
We will not go into DNSSEC in depth here because it is a topic that warrants several books by itself. What is important to understand is how we implement DNSSEC architecturally within dns_docker. The TL;DR version being "`dnsdist` doesn't understand DNSSEC but `nsd` and `unbound` do." 

`dnsdist`'s awareness is strictly limited to knowing whether the `DO` flag was set (`DNSSECRule()` function) and if the server or pool set `DO` to 'true.' It will pass through `DO` and relevant records (`RRSIG`, `DS`, `NSEC`, etc.) verbatim and is not capable of performing validation or verification of responses. DNSSEC responses can be controlled through the use of `DNSQuestion:getDO()` but that's about it.

Instead, we rely upon `nsd` and `unbound` which are capable of and configured by default to perform full chain validation. They are also fully capable of handling any future [root zone KSK rollovers](https://www.icann.org/resources/pages/ksk-rollover) without intervention. If queries are routed through `nsd` and `unbound` in their 'out of the box' configuration, then all responses for DNSSEC secured zones will be fully validated by the respective module.

`nsd` is capable of performing authoritative DNSSEC operations as compiled. Secondary zones will automatically have DNSSEC enabled with no changes (`dnssec-enable` is 'yes' by default.) If you want to use `nsd` to sign delegated zones as a primary server, you will need to make significant changes and install additional software. We do not recommend using the `nsd` module as the primary authoritative in general.

## Support for 853/TLS
dns_docker fully supports the port 853 TLS protocol, which is distinct from DNS over HTTP(S). The `unbound` module is configured by default to attempt to use port 853 TLS on all servers it queries. In order to reduce the risk of compromise, `unbound` uses a set of 3 client keys which are regenerated using blocking randomness on every boot.

Note that the client key regeneration can consume substantial entropy; each regeneration requires as much as 1MB of random data. Starting `unbound` will be blocked for the duration of key regeneration.

dnsdist supports serving DNS over TLS on port 853 by adding an `addTLSLocal()` entry to the user configuration. Please see the dnsdist manual for instructions on how to configure a TLS listener.

## Support for DNS over HTTP(S)
DNS over HTTP and HTTPS capabilities are provided by dnsdist. To enable the DoH server in dnsdist, add an `addDOHLocal()` entry in your user configuration. Please see the dnsdist manual for how to configure a DOH listener.

Performing queries over DoH/DoT is not supported as of dnsdist 1.5.0 but will be available in 1.6.0. Generally speaking, we do not recommend using DoH as an upstream server due to the increased overhead and latency. 

## Support for DNSCrypt and uncurving
Because of the high degree of complexity involved, dns_docker does not provide any defaults or tools for using DNSCrypt at this time. The `dnsdist` and `unbound` modules both have support for DNSCrypt as compiled, but further configuration is left to the user. `unbound` requires an additional piece of proxy software which is not provided at this time.

# Public Key Infrastructure integration
dns_docker is designed with modern API-centric certificate providers such as [Let's Encrypt](https://www.letsencrypt.org/), [Buypass](https://www.buypass.com/), and [Comodo](https://www.comodo.com/) in mind. Please note that these are examples and not to be construed as explicit endorsement or recommendations. Choose your certificate provider based on your own independent evaluation and needs. Internal CAs are also supported, but will require additional configuration.

dns_docker 1.1.x will ship with integrations for **ACME API-driven PKI**, defaulting to Let's Encrypt (for reasons of cost and availability.) However, any certificate provider is supported. By default, only certificates subordinate to Mozilla recognized root CAs will work without additional configuration. 

## "But how can PKI work in this setup?"
A lot more simply than people realize. Since `dnsdist` runs 'as the host' rather than an isolated container network, and other modules are proxied/NAT'd to appear as the host, a single host certificate will work for all modules without issue. 

From the client side, the `dnsdist` is designed for and fully supports SNI, and can act as multiple endpoints simply by adding additional certificates and named `addTLSLocal()` or `addDOHLocal()` entries.

# Dynamic DNS
This is out of scope for `dns_docker` at this time and is a future 'maybe' for the 2.0.x and later train.