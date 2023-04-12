To get started on this lab get the AD01 FS01 and WK01 all configured with the correct IP and on the LAN, Set the timezone and the hostname

Install ADDS on AD01 and make sure to set up a new forest with your domain name, After the domain the was created, Create A domain user

Join the other 2 onto the Domain and make sure to set the dns of the other servers to the domain controller when trying to join the domain

Afterward, to install Windows Admin Center you need to find the installation package online and run the installer. Afterward, navigate to the page associated and then you are loaded in 

How to setup remote desktop for WKS01

![image](https://user-images.githubusercontent.com/63372239/231222489-47cd323f-0585-457b-b932-7844fd03755e.png)

Afterward in WAC make sure to allow Remote Desktop connections as well when logining in, Include the domain name in the user name ex: bob-adm@bob.local

To add AD and DNS to WAC you need to go to settings and find the extensions page. Reload until the installed extensions go through and you should be able to find them there

Afterward its simply clicking on the boxs, entering their settings page and doing the configuration from there 

