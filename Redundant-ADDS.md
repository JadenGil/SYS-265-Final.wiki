Jaden Gilmond, 
Michael Coyne, 
Anthony Apostle

## Firewall setup
WAN IP:

10.0.17.206/24

LAN IP:

172.16.1.2/24

After the Firewall is setup and updated on the PFsense website (accessed by going to HTTP://172.16.1.2 in a browser) all of the machines should be able to connect to the internet when the Default Gateway and DNS are set to 172.16.1.2


## Creating a Redundant ADDS Server on DC1 and DC2

Both DC machines will use the same process to make their servers.

When you log into either DC system for the first time you'll want to enter `sconfig` in order to change the IP address and name of the computer

DC1:

AD01-hubert

IP 172.16.1.12/24


DC2:

AD02-hubert

IP 172.16.1.13/24

DNS and Gateway

172.16.1.2

After the computers have




