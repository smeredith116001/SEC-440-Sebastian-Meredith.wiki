Plan

Configure WEB02, HA01, HA02

Ensure the webpage is up on both

Set up the load balancers on HA's

Set up VYOS for OPT with Port forwarding and VRRP as well as another interface


Keepalived Conf 

/etc/keepalived/keepalived.conf CONFIG

apt-get install keepalive -y 

vrrp_instance VI_1 {

  state MASTER

  interface ens160

  virtual_router_id 51

  priority 100

  advert_int 1

  authentication 
{

    auth_type PASS

    auth_pass password
  }

  virtual_ipaddress 
{

    10.0.6.10/24
  }
}

HAPROXY Conf

apt install haproxy 

/etc/haproxy/haproxy.conf/ CONFIG


defaults

  mode HTTP

  timeout client 10s

  timeout connect 5s

  timeout server 10s

  timeout http-request 10s

frontend myfrontend

  bind *:80

  default_backend myservers

backend myservers

  server web01 10.0.5.100:80

  server web02 10.0.5.101:80

On both VYOS boxs 

del nat destination rule 10 translation address

set nat destination rule 10 translation address 10.0.6.10
