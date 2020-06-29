**USE OF OTHER PUBLIC OR PAID RESOLVERS IS NOT ONLY NOT RECOMMENDED, IT IS NOT SUPPORTED!**

## CloudFlare
In addition to failing to filter even 5% of active threats on the Internet, CloudFlare routinely engages in manipulation, alteration, and forging of both query and response. They also have a documented track record of both paid and free services giving preferential treatment to CloudFlare customers, resulting in a 'family filter' that blocks mental health resources but permits hate groups which are CloudFlare customers. 

**DO NOT USE CLOUDFLARE. THEY ARE NOT AN HONEST OR SECURE PROVIDER.**

## OpenDNS / Cisco Umbrella
OpenDNS requires a login and authentication process which we simply do not support at this time, nor do we have much interest in supporting it. Testing has shown their resolvers also still do not always do DNSSEC correctly, and this may reduce your network security as a result.

## DNS Filter
DNS Filter requires an authentication process which we do not support.

## Webroot
Webroot is just plain useless, but moreover, incompatible as it acts as a local proxy installed on the client and prevents queries from being properly handled by dns_docker.