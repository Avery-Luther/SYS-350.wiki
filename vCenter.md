# Installing vCenter
## Prep
Before installing vCenter, ensure that you have all of the DNS settings, ADDS settings, and NTP set up on all of the hosts needed for installation. On ESXi, that can be changed by going to Host, Manage, time&date, NTP Server. In this lab I am using pool.ntp.org. 
## Stage One
Insert the VCSA ISO into MGMT1 then run the vcsa-ui-installer/lin64/installer binary. Click through the installer using the creds for your ESXi box and any new vCenter root creds. Deploy the new VM with thin provisioned disks and on the internal network. If you get to the end with an error, you might have misconfigured the network interface for the new VM. 
## Stage Two
If you had an error, check the new VM's network interface and ensure that it is on the correct network, then connect to the address specified in a browser. Select the same NTP server as your ESXi host. When configuring your vCenter SSO, do not use your ADDS domain as the domain instead use vsphere.local.
## Updates
