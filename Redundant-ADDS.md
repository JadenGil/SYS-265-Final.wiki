Jaden Gilmond, 
Michael Coyne, 
Anthony Apostle

***

Link to Video

***


## Firewall setup
WAN IP:

10.0.17.206/24

LAN IP:

172.16.1.2/24

After the Firewall is setup and updated on the PFsense website (accessed by going to HTTP://172.16.1.2 in a browser) all of the machines should be able to connect to the internet when the Default Gateway and DNS are set to 172.16.1.2


## Creating a Redundant ADDS Server on DC1 and DC2

Both DC machines will use the same process to make their servers.

When you log into either DC system for the first time you'll want to enter `sconfig` in order to change the IP address and name of the computer

***

DC1:

AD01-hubert

IP 172.16.1.12/24

DNS and Gateway

172.16.1.2

***

DC2:

AD02-hubert

IP 172.16.1.13/24

DNS and Gateway

172.16.1.2

***

After the computers have been named and the IPs are set enter Powershell and use the following commands:

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` and once that downloads type `Install-ADDSForest -DomainName ___.local`

It will prompt you to enter the name of the domain you're creating and a passphrase. After it is done the machine will reset.

AD01 has a domain name of hubert.local and AD02 has a domain name of hubert2.local

## Adding MGMT01 to AD01 Domain

First, you'll want to change the DNS server to 172.16.1.12 for this to work. Once the IP Address is changed enter server manager and select the "Manage" drop-down tab in the top right corner. Within the dropdown menu select "Add Servers" and search in the "Domain Controllers" location and select "Find Now" AD01 will show up. From there you just need to select the system, click on the arrow icon and hit "OK"

![domaincontrol](https://user-images.githubusercontent.com/90208715/230466188-1bc00569-3f6a-4296-aff4-b7422a732838.PNG)


Those steps will add AD01 to the server but there are still a few more things to be done before it'll work properly. In the "All Servers" tab right click on AD01 and click on "Manage As" from there you just need to enter the proper credentials in. The last step is to promote AD01 to the domain controller and install the following:

![installed](https://user-images.githubusercontent.com/90208715/230466580-349a8daf-281c-427f-a48f-059ab09874f5.PNG)

The domain hubert.local is now successfully added!

## Adding MGMT to AD02 Domain 

Like before you need to go to Manage and select Add Server but now you'll need to select DNS and enter the IP address of AD02 in this case it is 172.16.1.13. the same steps from above should be followed from there (The server will not need promotion)

![added](https://user-images.githubusercontent.com/90208715/230469049-6c2a5548-0426-4844-894e-2be63b41db68.PNG)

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





