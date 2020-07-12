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

# Performance Contrast - DNSecure
The following benchmark test was performed against DNSecure running on a Raspberry Pi 3 Model A in a 'worst case' configuration and scenario, including inadequate electrical power (resulting in reduced clock), and is to illustrate the performance gap between dns_docker and DNSecure.

```
[Status] Started at: Sun Jul 12 14:54:47 2020
[Status] Stopping after 100000 runs through file
[Status] Testing complete (end of file)

Statistics:

  Queries sent:         5600000
  Queries completed:    5600000 (100.00%)
  Queries lost:         0 (0.00%)

  Response codes:       NOERROR 5000000 (89.29%), NXDOMAIN 600000 (10.71%)
  Average packet size:  request 29, response 75
  Run time (s):         256.195509
  Queries per second:   21858.306658

  Average Latency (s):  0.004110 (min 0.000374, max 0.086311)
  Latency StdDev (s):   0.001016
```

**If you need extremely high performance, you need DNSecure.**

# Security Oriented

## Performance Evaluation
This demonstrates the performance of various types of RPZ policies (QNAME, DROP, CNAME) against a known set of RPZs. The domains used for the RPZs in this test set are *entirely arbitrary* and this is strictly an indicator of *RPZ response performance*. This does not specifically indicate filter or data set efficacy. Any failure of an RPZ trigger (failing to perform the configured action) is considered a bug and potential security issue and raised directly with the appropriate upstream.