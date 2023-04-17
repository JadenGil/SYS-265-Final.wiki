Michael Coyne and Jaden Gilmond

## DHCP

To install DHCP you need to use the command `sudo yum install dhcp` on both DHCP systems

Once DHCP is installed on the machines the config file will need to be edited to the following (the directory is /etc/dhcp/dhcpd.conf)

DHPC1:

![image](https://user-images.githubusercontent.com/90208715/230922651-d65035ac-3d4e-4756-9eee-90dd25dfc36c.png)

DHCP2:

![image](https://user-images.githubusercontent.com/90208715/230924785-9373e7ee-f0fd-408f-8942-d94415a95089.png)


Once the config files have the proper setting run the following commands on both systems:

`systemctl restart dhcp`, `systemctl status dhcp`, `systemctl enable dhcp`, `firewall-cmd --add-service=dhcpd --permanent`, `firewall-cmd --reload`, and `firewall-cmd --list-all`

from here both workstations will be able to automatically get an IP

![image](https://user-images.githubusercontent.com/90208715/230924957-8e9f9f18-67b3-49c2-a2e8-82faee5e6345.png) 
![image](https://user-images.githubusercontent.com/90208715/230925796-a265d30a-e4d3-4a88-90e8-2718bdc387af.png)

## Docker Mediawiki installation

Installed Docker

Installed MediaWiki

![image](https://user-images.githubusercontent.com/90208715/230944146-0b42fcd2-fa85-47b6-b76f-e0c2d0365f40.png)


## Second Diagram 
![diagram2](https://user-images.githubusercontent.com/89803454/232542789-6d37eace-3864-4493-bab5-baaca3d77176.png)





