Plan

Configure WEB02, HA01, HA02

Ensure the webpage is up on both

Set up the load balancers on HA's

Set up VYOS for OPT with Port forwarding and VRRP as well as another interface

VRRP Config VYOS

![image](https://user-images.githubusercontent.com/63372239/217144937-058773de-bb59-439b-8ce5-74d6e11b58a6.png)


NAT 

![image](https://user-images.githubusercontent.com/63372239/217145048-8cf70718-51ee-473d-87ad-13c9e419fdf0.png)

PORT FORWARDING

![image](https://user-images.githubusercontent.com/63372239/217145091-55d36b1c-86f6-40f6-aa78-92ad14b04502.png)

Ubuntu Config

![image](https://user-images.githubusercontent.com/63372239/217145205-33f22bdc-7cd6-4500-9ce6-531d2abb131f.png)



Keepalived Conf 

/etc/keepalived/keepalived.conf CONFIG

![image](https://user-images.githubusercontent.com/63372239/217145400-19790f5c-54a9-4fdd-b988-a8c90089c912.png)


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

![image](https://user-images.githubusercontent.com/63372239/217145346-e73f2172-4716-4636-b956-1150f1ca74af.png)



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


HELPFUL LINKS 

https://linuxhostsupport.com/blog/how-to-install-and-configure-haproxy-on-ubuntu-20-04/
