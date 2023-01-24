SETUP DNS SEB

Tech Journal!

Week 1 

VYOS Commands
 
configure

set system host-name vyos01-sebastian


Interface Commands
set interfaces ethernet eth0 address 10.0.17.26/24 (WAN IP Address)

set interfaces ethernet eth1 address 10.0.5.2/24 (LAN IP Address)

Setting the Default Gateway and DNS

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  - GATEWAY

set system name-server 10.0.17.2 - DNS

Configuring vyos for NAT and DNS Forwarding

configure

set nat source rule 10 description "NAT FROM LAN to WAN"

set nat source rule 10 outbound-interface eth0 

set nat source rule 10 source address 10.0.17.0/24

set nat source rule 10 translation address masquerade

set nat source rule 10 description "NAT FROM LAN to WAN"

set nat source rule 10 outbound-interface eth1 

set nat source rule 10 source address 10.0.5.0/24

set nat source rule 10 translation address masquerade

Configuring VYOS for DNS forwarding

set service dns forwarding listen-address 10.0.5.2

set service dns forwarding allow-from 10.0.5.2

Configuration for PORT FORWARDING

