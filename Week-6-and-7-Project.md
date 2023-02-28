Make sure ubuntu is configured correctly on all 3 boxes like so(PUT THEM IN THE LAN OR IT WONT WORK)

![image](https://user-images.githubusercontent.com/63372239/221902387-c292669f-5bc1-4755-a3b4-ec1a97906220.png)

ClusterDB

https://www.howtoforge.com/how-to-setup-mariadb-galera-cluster-on-ubuntu-20-04/#prerequisites

I followed this guide for commands and I will show screenshots to fill in the gaps and talk about troubleshooting issues

For the galera-4 dependency you need to make sure you arent pulling any keys or repos just install normally

Refer to keepalived github to conf after you have completed as far as the guide for Galera and configure as such

To test Ping the virtual IP to ensure that everything is up and running 
