# IAM-Lab-1
Build and configure on-premise Active Directory Domain Service.
Provision and configure users and groups
Synchronize users and goups with Entra ID
Custom confguration(Entra Sync Connect)

Virtual Network Created with an address space of 192.168.1.0 /24
4 subnets created :
Web-Subnet 192.168.1.0/27
App-Subnet 192.168.1.32/27
DB-Subnet 192.168.1.64/27
AD-Subnet 192.168.1.96/27 (for the Active Directory Server)

Vm was then created in AD-Subnet
Active Directory Domain Service role was configured for the server
VM was promoted Active Directory
Created a static IP for for Domain Controller
