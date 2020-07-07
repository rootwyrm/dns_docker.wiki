dns_docker is designed to be user-extensible and user-configurable without interfering with other software. This means we use `/opt` because we are old hands at Unix and know what it means and is for. You do not know better than we do. Do not symlink `/opt` because you don't like it, this will cause problems. `/opt` is where non-system software with unusual layouts lives.

# The Starting Point: /opt/rootwyrm
Everything for dns_docker lives under `/opt/rootwyrm` because that's where I put almost all of my stuff. It's a good place to put stuff. Should you add it to your `$PATH`? No. That's the point of putting it there. So it doesn't contaminate your host unnecessarily. (And because sometimes I do stupid things like cause name collisions. Don't cause name collisions intentionally. It's beyond rude.)

# dnsdist: /opt/rootwyrm/etc/dnsdist
**IMPORTANT: the order in which files are loaded is important in dnsdist! Do not change the order of `includeDirectory()` statements!** 

dnsdist will load files in the following order:
1. `/opt/rootwyrm/etc/dnsdist/lua/*.conf` following numerical-alphabetical order (000-999, A-Z, a-z)
2. `/opt/rootwyrm/etc/dnsdist/*.conf` following numerical-alphabetical order (000-999, A-Z, a-z)
3. `/opt/rootwyrm/etc/dnsdist/maps/*.conf` following numerical-alphabetical order (000-999, A-Z, a-z)\

All certificate materials (PEM, DER, KEY, etc.) should be placed in `/opt/rootwyrm/etc/dnsdist/pki/`. When referenced in the configuration, the relative path is `pki/$FILENAME` and the absolute path is `/usr/local/etc/pki/$FILENAME`.

All files MUST be owned by the dnsdocker user (default uid:gid 5353:5353) including certificate materials.

## dnsdist: Where to place files
Lua functions should be placed in `/opt/rootwyrm/etc/dnsdist/lua/` and named `*.conf`. If the order of loading matters (e.g. functions which depend on other functions) then it is recommended to use numeric ordering, i.e. `000-base_functions.conf`, `010-more_functions.conf`, `999-final_functions.conf`. Lua functions are intended to be loaded before all other configuration directives. **Do not place configuration directives in the `lua/` directory.** You MUST place any maintenance functions in the `lua/` directory.

Pools, webservers, and other general configuration directives should be placed in `/opt/rootwyrm/etc/dnsdist/` and named `*.conf`. **Subdirectories will not be read even if additional `includeDirectory()` statements are defined.** Note that dnsdist configuration directives are *generally* additive and not substitution; if you define two `webserver()` statements with the same IP, dnsdist will fail to start because it will try to bind to the same IP and port twice.

Question to response *and* pool mappings should be placed in the `/opt/rootwyrm/etc/dnsdist/maps/` directory and named `*.conf`. It is *very strongly recommended* that you use numeric naming to enforce the order of loading, with the final catchall named `999-final.conf`. You don't have to do this, but trust us, it will make troubleshooting and managing rules much easier.

## dnsdist: Where to get more configuration help
`dnsdist` is unfortunately the least mature of the suite and as such, suffers from both a lack of documentation and a lack of clear examples. 
* [Official dnsdist website including documentation](https://www.dnsdist.org/)
* [Complete dnsdist reference in PDF](https://dnsdist.org/dnsdist.pdf)
* [APNIC DoT/DoH with dnsdist HOWTO](https://blog.apnic.net/2020/02/28/how-to-deploy-dot-and-doh-with-dnsdist/)
* [Official PowerDNS Blog - dnsdist](https://blog.powerdns.com/category/dnsdist/)

# Unbound: /opt/rootwyrm/etc/unbound
Unbound has a slightly more flexible directory structure in order to support it's use for Response Policy Zones, and due to less flexibility in Unbound itself. (For example, you cannot create your own custom functions in Unbound.) **Note that Unbound runs `chroot` within dns_docker, and the container path is `/usr/local/etc/unbound/`.**

Unbound will *only* load files in the pattern `/opt/rootwyrm/etc/unbound/*.conf`. However, these files may include additional directories or files one additional level deep. So you may have `my.conf` with `include: my2.conf`, but an entry in `my2.conf` of `include: my3.conf` will result in an error. Plain directories created under `/opt/rootwyrm/etc/unbound` will be passed to the container at the location `/usr/local/etc/unbound/conf.d`. 

For example:
* `/opt/rootwyrm/etc/unbound/rpz` == `/usr/local/etc/unbound/conf.d/rpz` 
* `/opt/rootwyrm/etc/unbound/my_rpz.conf` containing "`zonefile: "../rpz/block_these.zone"`"
* is equal to: `/usr/local/etc/unbound/conf.d/my_rpz.conf` containing "`zonefile: "/usr/local/etc/unbound/conf.d/rpz/block_these.zone"`"

All certificate materials (PEM, DER, KEY, etc.) should be placed in `/opt/rootwyrm/etc/unbound/pki/`. When referenced in the configuration, the relative path is `../pki/$FILENAME` and the absolute path is `/usr/local/etc/unbound/pki/$FILENAME`. Note that the `pki` path is a volume and not a subdirectory!

If you *really* want, you may create additional volumes under the `/usr/local/etc/unbound` directory. However, because of the `chroot` environment, it is generally easier to manage relative paths.

## Unbound: Where to place files
Aside from the `/opt/rootwyrm/etc/unbound/pki` directory, you are free to arrange files as you prefer. Note that `unbound` will **only** load files named `*.conf` in the `/opt/rootwyrm/etc/unbound/` directory initially, but these files may reference any number or style of subdirectories.

As a best practice, we generally recommend creating one or more subdirectories if you will be making use of RPZ or Unbound's secondary capabilities, and saving zone files in these directories.

## Unbound: Where to get more configuration help
Unbound is a highly mature and very widely used resolver suite, found in the base system of FreeBSD, OpenBSD, some Linux distributions, and many others; it is also used in products like PiHole, AdGuard, and more. Consequently there are just *too many* resources for us to reasonably list them all. Instead, we will provide some of the most useful:

* [NLnet Labs Official Unbound documentation](https://nlnetlabs.nl/documentation/unbound/unbound.conf/)
* [NLnet Labs Blog: Response Policy Zones in Unbound](https://medium.com/nlnetlabs/response-policy-zones-in-unbound-5d453de75f26)
* [Etherarp - Build an Ad Blocking DNS Server](https://etherarp.net/build-an-adblocking-dns-server/)
* [Sysadmin.name - Blocking ads with Unbound and DoT](https://sysadmin.name/blocking-ads-with-unbound-and-dot/)
* [DNS Privacy Project - Using Unbound as a DNS Privacy server](https://dnsprivacy.org/wiki/display/DP/Using+Unbound+as+a+DNS+Privacy+server) - **CAUTION**: do not disable UDP!
