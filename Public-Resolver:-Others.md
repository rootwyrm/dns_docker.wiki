## Providers Not Listed Here
We generally will not offer specific support or make any recommendations for or against any public open resolver without our own testing. Different providers have vastly different rules and standards. **The absence of a provider from this list is not a statement for or against them; it is a statement that we simply do not know enough about them.** 

dns_docker is fully capable and tested to work with nearly any resolver which follows a supported DNS protocol (UDP, TCP, or TLS) including arbitrary ports. This does NOT mean that it is guaranteed to work with extended feature sets such as user reporting, non-standard extensions, or with servers which require authentication or use of tunneling protocols.

## DNSFilter
[DNSFilter is exclusively a paid subscription service.](https://www.dnsfilter.com/pricing/) You must subscribe to DNSFilter to use their service.

DNSFilter paid subscriptions may require an authentication process which we do not support at this time. It may be possible to use dns_docker with DNSFilter by special arrangement with DNSFilter. We are open to discussing sponsorship or consulting for writing appropriate code to support DNSFilter authentication.

## Webroot
[Webroot is exclusively a paid subscription service.](https://www.webroot.com/us/en/business/dns-protection)

Webroot paid subscriptions require an authentication processes which we do not support at this time. It may be possible to use dns_docker with Webroot by special arrangement with Webroot. We are open to discussing sponsorship or consulting for writing appropriate code to support Webroot authentication.

## OpenDNS / Cisco Umbrella
OpenDNS is available as [free or paid use for home](https://www.opendns.com/home-internet-security/) or [paid subscription service for commercial activity as Cisco Umbrella.](https://umbrella.cisco.com/). If you are a business, you *must* subscribe to Cisco Umbrella.

OpenDNS paid subscriptions require an authentication processes which we do not support at this time. It may be possible to use dns_docker with Cisco Umbrella by special arrangement with Cisco. We are open to discussing writing appropriate code to support OpenDNS or Cisco Umbrella authentication.

## CloudFlare
In addition to failing to filter even 5% of active threats in our testing, CloudFlare routinely engages in manipulation, alteration, and forging of both query and response. They also have a documented track record of both paid and free services giving preferential treatment to CloudFlare customers, resulting in a 'family filter' that blocks health resources but permits hate groups which are CloudFlare customers. WE DO NOT AND WILL NOT SUPPORT CLOUDFLARE AS A RESOLVING SERVICE.

## Client-based Solutions
Client-side offerings proxy or force DNS queries to another server entirely, which completely bypasses dns_docker. We do not support this and do not recommend using these offerings.