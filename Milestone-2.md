Michael Coyne and Jaden Gilmond


***

Link to video: https://youtu.be/BYG2U53QHFA

***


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


## Ansible Connections

First you'll want to make a named user on the account and once the named user is created you'll want to make your public keys to share between all the Linux machines 

to create the RSA key pair you'll want to do the following:

run the command ssh-key -t rsa

Make sure that the id_rsa.pub key is in the correct directory! A password on the key is optional (But recommended)

`ssh-copy-id -i /home/hubert/.ssh/id_rsa.pub hubert@172.16.1.15`

You will now see an authorized_keys file in your .ssh/ directory that is located on the other boxes.

the file should contain the id_rsa.pub key that was created on mgmt2.

Then run the following commands:

`eval $(ssh-agent)` To get the PID

and

`ssh-add -t 14400` To set the time limit

You can now ssh into all other boxes on the server 

once finished create an ansible directory in the home/user directory and a roles directory in the ansible directory

![image](https://user-images.githubusercontent.com/90208715/234969007-e3263b2b-e08d-4178-aef8-28a258ff2799.png)

Make sure to uncomment this ^^^

after that is done you'll want an inventory.txt file in the ansible directory that looks like this:

![image](https://user-images.githubusercontent.com/90208715/234969277-b235f852-df1b-4595-b6dd-cd8ff00fa03d.png)

You can then run `ansible linux -i inventory.txt -m ping` and the output should look like this:

![image](https://user-images.githubusercontent.com/90208715/234969687-c4156327-5d24-4aea-b0b5-22156cdb5bbd.png)

You'll wanna update inventory.txt to look like this:

![image](https://user-images.githubusercontent.com/90208715/234969902-c6c13956-055d-4292-8064-59c55d525622.png)

in order for this to work you wanna run the following command in powershell on all of the windows boxes:


`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

`Start-Service sshd`

`Set-Service -Name sshd -StartupType 'Automatic'`

`Set the default shell to powershell with these commands`

`Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`

`New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

once installed you can run `ansible windows -i inventory.txt -m win_ping - admnistrator@hubert.local --ask-pass` and the output should look like this:

![image](https://user-images.githubusercontent.com/90208715/234970477-98be99e0-592f-446c-8aa6-3e76e5d77b90.png)

## Ansible playbook

for this demonstration I installed VIM onto util

My playbook looked like this:

![image](https://user-images.githubusercontent.com/90208715/235008949-7e389558-cccc-49af-804d-31f8a292bdfa.png)


and I ran `ansible-playbook js.yml` and it gave me this output:

![image](https://user-images.githubusercontent.com/90208715/235009071-a0f5fec5-5c98-4f2a-b9aa-54a94dd3d174.png)

## Ansible PLybook install using apt

I chose to install Nginx on docker using apt in an ansible playbook

![image](https://user-images.githubusercontent.com/90208715/235013384-4362dc67-2ec7-4fd6-bc97-dccee8f276a3.png)


this was the successful output:

![image](https://user-images.githubusercontent.com/90208715/235012980-447e1349-6eb5-41df-91a2-5ba60960ed33.png)

## Docker Mediawiki installation

Installed Docker

Installed MediaWiki

![image](https://user-images.githubusercontent.com/90208715/230944146-0b42fcd2-fa85-47b6-b76f-e0c2d0365f40.png)


## Second Diagram 

![image](https://user-images.githubusercontent.com/90208715/235173449-f75bffd9-95d5-43cb-9790-b1a6c1fa0499.png)






