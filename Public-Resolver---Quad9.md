# What is Quad9 and why do you recommend it?
[Quad9](https://www.quad9.net/) is a public resolver jointly operated by IBM, Packet Clearing House (aka AS42), and the Global Cyber Alliance. It is a free service which provides *threat-filtering* name resolution. Unlike larger name filtering providers, Quad9 is run by people who Know What The Hell They Are Doing. Independent tests have found Quad9 filters over 97% of requests for known malicious sites (as indexed by SANS) including those that were less than 24 hours old. 

The competition does not even come close in any testing performed; the "best" of the rest protects you from less than 60% of known malicious sites, and the biggest and loudest with the lowest number? Also has the lowest result, protecting you from *less than 1% of known malicious sites.* Additionally, Quad9 does not engage in manipulation of responses, and **does not financially benefit from forged redirects, selective blocking, or hosting threats.**

## Seeing Quad9 versus the competition
We'll use the domain `adobeflashupdate14.com` which is an active, ongoing malware site.

**Quad9 - PASS**
```
$ dig adobeflashupdate14.com @9.9.9.9

; <<>> DiG 9.16.2 <<>> adobeflashupdate14.com @9.9.9.9
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 4102
;; flags: qr rd ad; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1500
;; QUESTION SECTION:
;adobeflashupdate14.com.                IN      A

;; Query time: 27 msec
;; SERVER: 9.9.9.9#53(9.9.9.9)
;; WHEN: Mon Jun 29 10:49:20 EDT 2020
;; MSG SIZE  rcvd: 51
```

**CloudFlare - FAILURE**
```
$ dig adobeflashupdate14.com @1.1.1.2

; <<>> DiG 9.16.2 <<>> adobeflashupdate14.com @1.1.1.2
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 34072
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1452
;; QUESTION SECTION:
;adobeflashupdate14.com.                IN      A

;; ANSWER SECTION:
adobeflashupdate14.com. 600     IN      A       212.32.237.101

;; Query time: 147 msec
;; SERVER: 1.1.1.2#53(1.1.1.2)
;; WHEN: Mon Jun 29 10:50:11 EDT 2020
;; MSG SIZE  rcvd: 89
```

**OpenDNS / Cisco Umbrella (commercial) - FAILURE**
```
$ dig adobeflashupdate14.com @208.67.222.222

; <<>> DiG 9.16.2 <<>> adobeflashupdate14.com @208.67.222.222
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 39786
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;adobeflashupdate14.com.                IN      A

;; ANSWER SECTION:
adobeflashupdate14.com. 600     IN      A       212.32.237.101

;; Query time: 136 msec
;; SERVER: 208.67.222.222#53(208.67.222.222)
;; WHEN: Mon Jun 29 10:51:12 EDT 2020
;; MSG SIZE  rcvd: 67
```

**DNSFilter - FORGED REDIRECT**
```
$ dig adobeflashupdate14.com @103.247.36.36

; <<>> DiG 9.16.2 <<>> adobeflashupdate14.com @103.247.36.36
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 29673
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;adobeflashupdate14.com.                IN      A

;; ANSWER SECTION:
adobeflashupdate14.com. 30      IN      A       45.32.196.109

;; Query time: 43 msec
;; SERVER: 103.247.36.36#53(103.247.36.36)
;; WHEN: Mon Jun 29 10:53:12 EDT 2020
;; MSG SIZE  rcvd: 56
```

# How do I use Quad9?
The `dnsdist` module comes pre-configured with the capability to use Quad9 by default. Simply add a map to dnsdist that looks like this:

```
addAction(".", PoolAction("quad9"))
```

It is important to use the pre-defined `quad9` pool in dnsdist as this has the rate limits correctly defined. Quad9 will return a `NORESULT` if your IP exceeds their rate limits on the assumption that you are an abuser or attacker. The query rate limit when combined with the dnsdist cache is generally enough for smaller networks.

# I want to use Quad9 but I keep having problems with the defaults!
Despite being a free service and a 501(c)3 non-profit, Quad9 does offer support. When you run into problems while using our defaults, we recommend you contact them for assistance.

# I want to use Quad9 for my business, but my query rate is too high
A good first step is to adjust your caching to be more aggressive in order to reduce repeated queries:
```
quad9cache = newPacketCache(100000, {numberOfShards=16})  -- Cache the last 100,000 responses while respecting TTLs
getPool("quad9"):setCache(quad9cache)
```

For very large users, we recommend contacting *us* first to discuss configuring dns_docker as a combined resolver and threat feed first, before contacting Quad9 to discuss arrangements for large query volumes.