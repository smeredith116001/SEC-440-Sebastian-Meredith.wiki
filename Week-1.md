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

vyos@vyos#  set nat destination rule 100 description "Port Forwarding

vyos@vyos#  set nat destination rule 100 destination address 10.0.5.100

vyos@vyos#  set nat destination rule 100 destination port 80

vyos@vyos#  set nat destination rule 100 inbound-interface eth0

vyos@vyos#  set nat destination rule 100 protocol tcp

vyos@vyos#  set nat destination rule 100 translation address 10.0.17.26

vyos@vyos#  set nat destination rule 100 translation port 80

Configuration for VRRP


set high-availability vrrp group vyos address '10.0.5.1'

set high-availability vrrp group vyos interface 'eth1'

set high-availability vrrp group int priority '100' (Priority is set based on which one is the master)

set high-availability vrrp group int vrid '10' (Make sure these are the same 

Notes

Make sure to have the system configured with SSH before doing google authenticator it can mess up somethings

Always check that connectivity is good on all devices before trying to complete deliverables 


Helpful Links 

https://www.freecodecamp.org/news/the-ultimate-guide-to-linux-creating-a-sudo-user/
