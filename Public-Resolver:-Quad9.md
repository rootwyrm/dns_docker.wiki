# What is Quad9 and why do you provide it as a default?
[Quad9](https://www.quad9.net/) is a public resolver jointly operated by IBM, Packet Clearing House (aka AS42), and the Global Cyber Alliance. It is a free service which provides *threat-filtering* name resolution. Quad9 is run by people who Know What The Hell They Are Doing. Independent tests have found Quad9 filters over 97% of requests for known malicious sites (as indexed by SANS) including those that were less than 24 hours old.

The competition does not even come close in any testing performed; the biggest and loudest of the free public filtering resolvers? Has the absolute worst result, protecting you from *less than 1% of known malicious sites.* This is worse than useless, because it creates a completely false sense of security. You believe you are being protected, so let your guard down, when in fact you are *not being protected at all.*

Among all providers, Quad9 is the only one which is a 501(c)3 non-profit, is free for all users, does not engage in manipulation of responses, and **does not financially benefit from forged redirects, selective blocking, or hosting threats.**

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

## Why are you labeling a forged redirect bad?
It is important to first understand that **forging responses is not itself an indicator of good, bad, or broken behavior**. It can be any of these. Forging responses is a fundamental part of [Response Policy Zones](https://www.dnsrpz.info/) (aka DNS firewalling) and should play a key role in securing your network. 

An example of unacceptable DNS forging is the behavior Comcast and other large ISPs have and some continue to engage in, where they forge a response for records *which do not exist*; transforming an `NXRECORD` into a fraudulent `A`. These should always be described as fraudulent and hijacking, because they are creating a domain that doesn't exist (thus, a fraudulent domain registration.) They violate the fundamental principles of the domain name system, and are exclusively abused by redirecting victims to extremely low-quality 'search engines' that are often little more than hosts of malvertising and pervasive tracking.

DNSFilter redirects your traffic to what is called a 'capture page.' `45.32.196.109` in this case, is "unknown.dnsfilter.com". This capture page attempts to ascertain additional information related to the query when possible and basically informs you that you were trying to go somewhere bad. This is a good example of what a properly constructed RPZ should do; it should prevent malicious actors and actions. However, this landing page is controlled by DNSFilter. Meaning that you as a network or systems administrator do not know which of your users ended up there without subscribing to DNSFilter's service.

Our policy is very simple: **any RPZ which redirects as opposed to returning an NXRECORD, or which manipulates any valid DNS record for any reason, should be chosen exclusively and solely by the user. Any service which redirects as opposed to returning solely an NXRECORD, or which alters any non-threat record in any way will not be provided as a default in dns_docker without regard for the provider or the purpose or content of the redirection.**

We have no problem at all with DNSFilter or similar services, and redirects can serve a *legitimate security purpose*. Redirects can capture traffic for analyzing threats and risks to your network. They can alert users that they have visited a compromised site. The list of what and why to use response spoofing to redirect traffic is as long as your arm.

**However, we consider it absolutely critical that the user themselves make an informed decision as to whether or not they wish to use redirects, and to decide which service is correct for them.** A service which redirects the traffic (as opposed to simply stopping it) to a 'you did a bad thing' page can result in serious confusion and upset users, especially if nobody was expecting it.

**Similarly, providing Quad9 as an available default should not be taken as any specific endorsement of Quad9 or the companies that make up the partnership; nor should it be taken as a condemnation of commercial providers!** In both our testing and that of independent outlets, Quad9 has been shown to have the highest effectiveness and reliability of all no-cost filtering public resolvers which do not redirect. 

Should we become aware of another service which offers similarly high effectiveness, and only filters threats at the same price point of $0.00 then we will be more than happy to add them as a default option as well.

How committed are we to this? I run turnoffdoh.com (which runs the DNSecure architecture,) and you will never see it added as a default to dns_docker. Why? Because it manipulates a valid record (use-application-dns.net) specifically to change the behavior of user applications. Even though it does nothing more than prevent Firefox from using an information harvesting DNS-over-TLS provider, this would be against our policy.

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