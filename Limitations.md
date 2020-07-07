# Protocol Stacks
## Native IPv6 is not possible
Native IPv6 simply does not work due to inherent defects in Docker's fundamental design which are extremely unlikely to ever be overcome. If a name server is only reachable via IPv6, then it will fail to resolve. If you require native IPv6, then you must use DNSecure.

# Functions - General
## NOTIFY requires use of alternate port exclusively
If using `nsd` or `unbound` as a secondary authoritative or RPZ secondary, `NOTIFY` messages will not be delivered to the corresponding module. This is because they will request port 53, and will land on dnsdist. While they can be forwarded using dnsdist and a `TeeAction()` this is **not recommended** and is not possible if both `nsd` and `unbound` are acting as secondaries.

Instead, disable port 53 on the respective modules and use only the corresponding alternate port (10530 for nsd and 10531 for unbound.)

## Very large AXFRs may fail
Under certain conditions, very large `AXFR`s (>400k records) may stall and fail due to issues in the Docker networking stack. These can result in truncated or stalled transfers in rare instances. It is recommended to force `IXFR` for all very large datasets as best practice.

# Functions - dnsdist
## Do Not Use Very Large Sets!
`dnsdist` is NOT designed for extremely large datasets as commonly found in RPZ solutions. The maximum 'safe' set is 10,240 per `SuffixMatchNode()` set and this will make restarts and configuration checks extremely slow. 

You should use the `unbound` component for RPZ sets, especially very large ones.

## dnsdist cache does not work if clients use EDNS0 or COOKIES
This is a known issue in dnsdist. It is covered in [pdns:issue#5131](https://github.com/PowerDNS/pdns/issues/5131)

## Some Lua functions extremely slow on arm/v7 and arm64
This is a known issue in dnsdist and luajit that is actively being investigated upstream. If running on arm/v7 or arm64, FFI functions should be avoided where possible.

# Functions - nsd
## NOT a turnkey Internet authoritative
If your intent is to use nsd as both internal and authoritative for your domains, the default configuration as shipped cannot and should not be used as an Internet-facing authoritative resolver! You will need to perform significant additional configuration which is not covered here. **As a matter of best practice, your `NS` servers should never also be a recursing server!**

The nsd module is provided as a convenience authoritative as required typically for hosting and Active Directory environments with non-public delegations. If your delegation is non-public, you **must** configure `nsd` as a secondary *and* configure `forward-zone` or `stub-zone` statements in unbound.

## Authenticated AXFR/IXFR not possible with Active Directory
It is not possible to perform fully authenticated transfers of domains with Active Directory DNS servers. This is due to the technical limitations of Active Directory DNS and nsd; nsd relies on `TKEY` authentication which AD DNS does not support (including 2019.)

# Functions - unbound
## Bind as RPZ primary frequently fails
This is a known issue being worked on. Using a bind primary for RPZ will sometimes get zero-length transfers or mangled entries. Please do not open bugs or support cases with either NLnet or ISC regarding this; it is specific to dns_docker.

## Large RPZs can cause hard-lock or total failure of RPi4
Very large RPZ zones (>250k records) can cause a full hard-lock of RPi4's for several minutes during `check-config` and `start`. Larger sets (anything over 32MB) will cause a complete halt due to repeated IO controller crashes, indicated by a solid green LED. Unbound is, in fact, fully capable of handling sets of this size and this is purely a disk and controller issue. This same issue occurs on external USB thumb drives.

Splitting large RPZ files into smaller chunks will not help because Unbound will only increase the IO load then by attempting to load in parallel. The same issue will occur with `url:` as it will download the zonefile to disk and attempt to load it. For extremely large RPZ sets the only solution at this time is to have Unbound act as a secondary to a much more powerful server, or to place all dns_docker volumes on an external disk (SSD or mechanical.)