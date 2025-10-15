# Installing vCenter
## Prep
Before installing vCenter, ensure that you have all of the DNS settings, ADDS settings, and NTP set up on all of the hosts needed for installation. On ESXi, that can be changed by going to Host, Manage, time&date, NTP Server. In this lab I am using pool.ntp.org. 
## Stage One
Insert the VCSA ISO into MGMT1 then run the vcsa-ui-installer/lin64/installer binary. Click through the installer using the creds for your ESXi box and any new vCenter root creds. Deploy the new VM with thin provisioned disks and on the internal network. If you get to the end with an error, you might have misconfigured the network interface for the new VM. 
## Stage Two
If you had an error, check the new VM's network interface and ensure that it is on the correct network, then connect to the address specified in a browser. Select the same NTP server as your ESXi host. When configuring your vCenter SSO, do not use your ADDS domain as the domain instead use vsphere.local.
## Updates
Normally to update, you would go to the management interface which is hosted on the vcenter page on tcp port 5480, then go to the update page where you could check for updates. Due to the Broadcom acquisition of VMWare, the domain to pull updates was changed with the only way to secure the new link being to verify the license with Broadcom. Because we are using a trail version of vCenter and ESXi, that means we cannot update them. 

# Configuration

## ADDS Integration
To allow logins with AD credentials, log into the main vSphere page on port 443 as an admin. Go to the hamburger menu in the top left then to administration. Scroll down to configuration then click Active Directory Domain. Select join AD, then enter the domain admin credentials. Restart the server (System Configuration -> select node -> reboot node), then log back in with the vSphere admin. Now go to to the same administration page, then select Users and Groups then Groups at the top. Select the Administrators group then Add Members. From here change the domain to the AD domain, then add the account that needs elevation. Log out, then you should be able to admister the server with your domain user.<br>
**Source for ADDS Integration:** https://community.spiceworks.com/t/how-to-connect-vcenter-to-an-active-directory-domain/1014359

# Deploying VMs

## From Scratch

Select New virtual machine from the actions menu of the server you want to deploy the VM on then fill out the form.

## From OVF/OVAs

From the server you want to deploy from, select deploy an OVF Template then fill out the form. 

## From A Template and Specification

To create a template, create a VM from scratch, select it, go to actions -> templates -> convert to template. From there, got to the hamburger menu -> shortcuts -> VM customization specifications -> New then fill out the form with how you want to template the VMs. <br>

To create a VM from the template, go to actions -> New VM from this template. Fill out the form, make sure to check Customize the operating system and select your specification. 

# The Managed Object Browser
The Managed Object Browser (MOB) is a tool within vCenter for finding objects that are accessible via the vCenter API using an SDK like [[Pyvmomi]]. To access it go to your https://vcenterHostName/mob. 
## Useful Objects
* `content.about` returns basic information about the server
* `content.sessionManager.CurrentSession` returns information about your API session
* `content.rootFolder.childEntity` will return the list of datacenters
* `datacenter.vmFolder.ChildEntity` where datacenter is one of the datacenters in the list above, will return all of the VM and VM group objects within that datacenter.
* `vm.name` where vm is one of the vms from the list above will return a VMs name
* `vm.summary.runtime.powerstate` will return a power state for the VM regardless of if VMware tools is installed
* `vm.guest` will return objects that utilze VMware tools on the guest.
* `vm.guest.ipAddress` Returns a VM's IP address. 