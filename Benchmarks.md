This is where we stick our benchmarks. Because everyone loves benchmarks.

# Performance Oriented
Our performance benchmark sets are open source and stored in the public repository as part of the CI suite.

## Raspberry Pi 4, 4GB, microSD, Alpine 3.12
### root-servers query set (2,600,000 query stride)
```
Statistics:

  Queries sent:         2600000
  Queries completed:    2598925 (99.96%)
  Queries lost:         1075 (0.04%)

  Response codes:       NOERROR 2598925 (100.00%)
  Average packet size:  request 36, response 506
  Run time (s):         156.768265
  Queries per second:   16578.132060

  Average Latency (s):  0.003722 (min 0.000261, max 0.068626)
  Latency StdDev (s):   0.005671
```

# Security Oriented

## Performance Evaluation
This demonstrates the performance of various types of RPZ policies (QNAME, DROP, CNAME) against a known set of RPZs. The domains used for the RPZs in this test set are *entirely arbitrary* and this is strictly an indicator of *RPZ response performance*. This does not specifically indicate filter or data set efficacy. Any failure of an RPZ trigger (failing to perform the configured action) is considered a bug and potential security issue and raised directly with the appropriate upstream.

## Filtering Evaluation
This is a run against a private "known malicious actors" set to test filtering performance of both dns_docker and third party providers. We only provide results as a percentage of pass/fail, expecting `NORESULT` or `NXRECORD` for >=99% of records in our high confidence set. Because this set is *very* fast updating and extremely large (over 500,000 entries) there is expected lag time - 1% of records is *over 5,000 malicious domains*, so we're actually being very generous. Long-lived bad actors - defined as known malicious sites in existence more than 6 months - are also given significant additional weight. (1 long-lived domain is treated as -0.01%.) Long-lived bad actors tend to be especially dangerous as this is an indicator that they are highly resistant to takedown efforts or are routinely compromised.

Note that we do not perform *any* QPS testing of public resolvers and specifically rate-limit our queries when performing testing.

**The security benchmark record set is NOT open source OR public and we will not publish any contents, only the fail/pass percentages.**

### CloudFlare (1.1.1.2)

### Neustar (156.154.70.2)

### OpenDNS (208.67.222.222)

### Quad9 (9.9.9.9)

### Yandex (77.88.8.2)
