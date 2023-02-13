# VPN

Configured on UDMP, access through key and username/pwd


# DuckDNS++ for HA

Configured ducdns-domain 

Open UDMP firewall for 433, point to NGNIX-reverse proxy IP/docker

Ngnix-reverse-proxy forward traffic from duckdns-domain to HA IP/port


# DuckDNS++ for HA-test2

Configured ducdns-sub-domain 

use the previously configured "UDMP firewall for 433, point to NGNIX-reverse proxy IP/docker"

Ngnix-reverse-proxy forward traffic from duckdns-domain to HA-test2 IP/port

