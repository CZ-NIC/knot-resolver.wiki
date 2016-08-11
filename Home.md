# Knot DNS Resolver Wiki

This is a collection of notes, changelogs and articles for now.

## Changelog

* 1.0 → 1.1.0
  * RFC7873 DNS Cookies
  * RFC7858 DNS over TLS
  * Added HTTP/2 interface module with automatic ephemeral TLS certs
  * Added Prometheus metrics endpoint
  * Added DNS firewall and web interface for it
  * Optimised outbound TCP queries
  * Drop QNAME minimisation when getting REFUSED (compatibility with broken clients)
  * Fixed broken validation special cases
  * Fixed memleaks on program exit

## Articles

* 1.1: [[HTTP/2 interface & DNS Firewall|HTTP-2-interface-&-DNS-firewall]]

## How to