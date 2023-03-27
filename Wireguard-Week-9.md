Great Documentation to get started 

https://www.wireguard.com/quickstart/

For this lab you want to start by following the basic configuration for an AWS instance and then get the keys setup on the boxs

I used the wireguard documentation for the commands to get the setup 

![image](https://user-images.githubusercontent.com/63372239/226649179-adbb59bb-59c5-41b0-940b-40f2f3d53eba.png)

Helpful commands for once wireguard is setup

Start with - wg-quick up wg0

Stop with  - wg-quick down wg0

Show status with - wg show

For this lab I had to reset the IP after the 4 hour time limit was complete so make sure to edit the wg0.conf on xbuntu-lan and use wg show to ensure that the connection is reestablished with the new IP

For the next part on AWS install apache2 and create an index.html file via /var/www/index.html

Then go into /etc/apache2/ports.conf and change the line to use port 8080 instead of 80

Lastly edit wg0.conf to add in the Ip of one of our webservers inside our SEC-440 net web 

Then in the interface section of wg0.conf include these lines (The ens is decided by the outbound interface)

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE 

PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE 

Lastly turn on forwarding via

sysctl -w net.ipv4.ip_forward=1 

sysctl -p




