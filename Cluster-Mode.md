# What is Cluster Mode?
One of the most important things to understand about dns_docker is to **never run more than one group per physical host**. Don't do it. If you do this, you are doing it wrong, end of story. Cluster Mode is designed to take advantage of **multiple physical hosts** to provide increased capacity and resilience. dns_docker is designed to be extremely efficient and scale through the use of *many small hosts* (e.g. RPi3, RPi4, small VMs, etc.) and to scale in large environments through the use of Anycast.

Every installation is by default, both Standalone and Cluster. Any host can be either or both at once.

# Are there any special hardware requirements for Cluster Mode?
The requirements for cluster mode are the same as standalone mode: 512MB of RAM and a stable network. Again, do not attempt to run dns_docker on WiFi. You will have a bad time no matter how good you think your AP is. Remember the all important haiku:
```
It's not DNS.
There's no way it's DNS.
It was DNS.
```

# How do I use Cluster Mode?
dnsdist is always strict-standalone; you should never balance dnsdist to dnsdist. This is wrong and will result in nothing but problems. nsd and unbound are the core 'cluster' components. In order to support cluster mode, you only need to define a pool using the cluster mode ports (which are exposed on the host) instead of the compose ports (which are isolated to the `dns_docker` network.)
* dnsdist: 53, 443, 853, 8053
* nsd: 53 (compose), 10530 (cluster)
* unbound: 53 (compose), 10531 (cluster)

## Configuring the Cluster Mode pool
```
newServer( { address="host1:10530", pool="cluster.auth", name="host1", tcpFastOpen=true, qps=100} )
newServer( { address="host2:10530", pool="cluster.auth", name="host2", tcpFastOpen=true, qps=100} )
newServer( { address="host1:10531", pool="cluster.recursor", name="host1", tcpFastOpen=true, qps=100} )
newServer( { address="host2:10531", pool="cluster.recursor", name="host2", tcpFastOpen=true, qps=100} )

setPoolServerPolicy(leastOutstanding, "cluster.auth")
setPoolServerPolicy(leastOutstanding, "cluster.recursor")

authClusterCache     = newPacketCache(10240, {numberOfShards=8})
getPool("cluster.auth"):setCache(authClusterCache)
recursorClusterCache = newPacketCache(10240, {numberOfShards=8})
getPool("cluster.recursor"):setCache(recursorClusterCache)

addAction(RegexRule("\.*myauthoritative\.*"), PoolAction("cluster.auth")) -- Note: regex is case-insensitive!
addAction(".", PoolAction("cluster.recursor")
```
**NOTE** While it is possible to also cluster the `localroot` pool by adding a cluster member to the existing pool, it is not recommended. The `localroot` pool is intended specifically to serve as a fast-updating fast-responding replacement for root-hints. Sending queries across the wire defeats this purpose.

**IMPORTANT** You must add or update ACLs within dnsdist, nsd, and unbound appropriately!

# Configuring an authoritative NSD cluster of secondaries
When configuring NSD as a secondary, most AXFR and IXFR will send to port 53 by default, which will result in the traffic landing on dnsdist *which will not pass it through by default*. It is not recommended to use dnsdist to pass through `NOTIFY`, `AXFR`, or `IXFR` as this will invariably result in extremely complicated maps.

Instead, when configuring your pattern in nsd you should make use of the `outgoing-interface` directive within each pattern like so:
```
pattern:
  name: "myzone"
  multi-master-check: yes
  allow-axfr-fallback: yes
  outgoing-interface: 0.0.0.0@10530    # This is the important part; any interface, port 10530

zone: "mydomain.com"
  name: "mydomain.com"
  include-pattern: "myzone"
```