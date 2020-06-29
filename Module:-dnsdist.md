# dnsdist general configuration

dnsdist is configured so that it will be fully functional by default, while supporting extensive customization through includes. The most critical thing is to not name any local pool `localroot`; this is reserved for ICANN transferred domains including `ROOT-SERVERS.net`. 

Four pools are created by default:
* localroot - reserved for ROOT-SERVERS.NET and ICANN transfers (see ICANN Secondary for more information)
* authoritative - dns_docker NSD instance for authoritative domains
* recursor - dns_docker Unbound instance for recursive queries
* quad9 - [Quad9](https://www.quad9.net/) public resolvers with active malware filtering, operated by GCA/IBM/PCH

## Configuration Directory Layout
Files in configuration directories will be read in numerical-alphabetical order, after following this specific order:
* /opt/rootwyrm/etc/dnsdist/conf.d (/usr/local/etc/dnsdist/conf.d)
* /opt/rootwyrm/etc/dnsdist/lua (/usr/local/etc/dnsdist/lua)
* /opt/rootwyrm/etc/dnsdist/maps (/usr/local/etc/dnsdist/maps)

Critical configuration directives such as cache pools, listener addresses, webserver settings, DNSCrypt, and DoH/DoT should be configured in files in the `conf.d` directory. Files in this directory must end in `.conf`.

Lua snippets and scripts should be placed in the `lua` directory *excluding inlines* such as automatically assigning pools to a cache. Files in this directory may be named `.conf` or `.lua`.

All lookup maps should be placed in the `maps` directory. It is strongly recommended to follow a naming convention like `00-local.conf`, `10-adservers.conf`, `99-allothers.conf` in order to guarantee the order maps are loaded in. Note that in the event of `00-a.conf` and `00-b.conf`, the order of loading may not be guaranteed. 

## Default Interfaces, ACLs, and Rate Limits
By default dnsdist is configured with two listener threads on the Docker IPv4 address and one thread on localhost. The webserver is bound to the Docker IPv4 address only.

By default, ACLs permit `127.0.0.0/8` and `172.16.0.0/12` (hard coded at this time.) When adding ACLs, use the `addACL` command, **not** `setACL`. `setACL` will clear all prior ACL rules each time it is encountered.

The `authoritative` and `recursor` pools have a rate limit of 50qps, while the `quad9` pool has a rate limit of 20qps (10 * 2). The rate limit for the `authoritative` and `recursor` pools may be adjusted freely, but **do not change the rate limit of the `localroot` or `quad9` pools.** Changing these rate limits may result in hitting upstream limiters which will cause name resolution to fail!