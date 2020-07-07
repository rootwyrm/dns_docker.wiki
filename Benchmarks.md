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
This is a run against a private "known malicious actors" set to test filtering performance of both dns_docker and third party providers. We only provide results as a percentage of pass or failure based on expecting `NORESULT` or `NXRECORD` based on our high confidence set. (Treating both equally.) 

In order to receive a passing grade, a resolver must block no less than 98% of domains in our high confidence set, and less than 100 'long-lived' bad actor entries. We give special weight to long-lived bad actors as these are known malicious sites that have been in existence for at least 6 months, indicating that they are highly resistant to takedown or are repeatedly compromised. This can make them especially hazardous to users.

Note that we do not perform *any* QPS testing of public resolvers and specifically rate-limit our queries when performing testing. We also do not perform homoglyph tests, as these cannot be performed fairly or consistently due to varying support for IDN, and offer limited benefit with most browsers implementing some form of homoglyph protection.

**The security benchmark record set is NOT open source OR public and we will not publish any contents, only the pass/fail information.**

* "Well you guys are just using the same dataset as <provider that passes>!" Could be we are - it's not something we coordinate. 
* "Well what about all the unknown ones they block!?" Besides the risk of false positives, we're working off a known bad actor list. 
* "Your test is invalid because it looks for NXRECORD!" ... that is literally what the provider says to test for, so, okay then buddy?
* "Your data set is way too large! There's no way there's that much malware out there!" You're right: there's *even more*. The Zeus botnet circa 2014, which netted the operators over $100M, automatically registered more than 1,000 random domains *per week* over more than a year. The banjori malware banjori comprises over *439,000 domain names*. [These domains continue to be active in 2018 and beyond](http://faculty.washington.edu/mdecock/papers/rsivaguru2018a.pdf), indicating these threats are still active.

### CloudFlare (1.1.1.2)
July 6, 2020: **FAIL** - dropped below threshold before 20% completion

### Neustar (156.154.70.2)
July 6, 2020: **FAIL** - could not achieve threshold at any point after 5%

### OpenDNS (208.67.222.222)

### Quad9 (9.9.9.9)

### Yandex (77.88.8.2)
