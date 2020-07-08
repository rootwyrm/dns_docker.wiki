Setting up dns_docker for full TLS support including DNS over TLS (port 853) and DNS over HTTP(S) (port 443) is actually pretty easy, and can be put together in three very simple steps.

# Step 1: Understand the directory structure
The first and most important directory to know is `/opt/rootwyrm/etc/pki`; this is where you should place all of your certificate materials. (We'll leave how you manage those up to you.) This directory is *shared* by all modules as a read-only volume. This means that the consumers CANNOT write data to this area by default.

The `/opt/rootwyrm/etc/pki` directory is mapped to a `pki/` subdirectory at the base of each module's configuration tree:
* dnsdist: `/usr/local/etc/pki`
* nsd: `/usr/local/etc/nsd/pki`
* unbound: `/usr/local/etc/unbound/pki`

So: just put your certificates and keys in `/opt/rootwyrm/etc/pki`. Simple as that.

# Step 2: Get your certificates
This is left as an exercise to the user at this time; development is ongoing in order to include a deploy/renew hook for `acme.sh` (but this will be done after auto-reload on configuration changes. So it might be a little while.)

# Step 3: Configure modules to use your certificates
This is the "hard" part. Which isn't actually hard. We're going to assume that we used Let's Encrypt with acme.sh, you already copied everything to the right place, our IP is `10.10.10.10`, and our hostname is `resolver.example.com`. So it's time to just dive right in and show you how it's done:

## dnsdist
Create the file `/opt/rootwyrm/etc/dnsdist/tls.conf`

```
addTLSLocal("10.10.10.10:853", "/usr/local/etc/pki/resolver.example.com.cer", "/usr/local/etc/pki/resolver.example.com.key")
addDOHLocal("10.10.10.10", "/usr/local/etc/pki/resolver.example.com.cer", "/usr/local/etc/pki/resolver.example.com.key")
-- XXX: I owe you a 'spoof an answer so the certificate always works' part here -Phil
```

Restart dnsdist: `docker exec -it dnsdist service dnsdist restart`

Done!

## nsd
Create the file `/opt/rootwyrm/etc/nsd/tls.conf`

```
server:
  ip-address: 0.0.0.0@853     ## You must specify a TLS listener!
  ## Remember that tls.conf actually lives at /usr/local/etc/nsd/conf.d !
  tls-service-pem: ../pki/resolver.example.com.cer
  tls-service-key: ../pki/resolver.example.com.key
```

Restart nsd: `docker exec -it nsd service nsd restart`

Done!

## unbound
Create the file `/opt/rootwyrm/etc/unbound/tls.conf`

```
server:
  ip-address: 0.0.0.0@853     ## You must specify a TLS listener!
  ## Remember that tls.conf actually lives at /usr/local/etc/unbound/conf.d !
  tls-service-pem: ../pki/resolver.example.com.cer
  tls-service-key: ../pki/resolver.example.com.key
```

Restart unbound: `docker exec -it unbound service unbound restart`

Done!