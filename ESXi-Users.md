## Creating ESXi Host Users
I wanted to ensure that I wasn't rolling root on ESXi, so I opted to add a named administrative user to my server. To do this I logged into my root user, went to Host, Manage, Security and Users, Users then selected add user. 
<img width="1279" height="863" alt="{F101F4EC-1E87-431D-B034-1D6A848F795A}" src="https://github.com/user-attachments/assets/715b22eb-640b-430f-b25c-9b4fb1745028" /> <br>
After that I then right clicked Host on the side bar then selected add user and filled in the Admin role for my account.
<img width="1277" height="832" alt="{EB2BB8B4-C24F-4CCF-B3FD-8653791B35AA}" src="https://github.com/user-attachments/assets/67673f77-6458-418c-8ab6-b6065d36e244" />

More information: <br>
https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/add-a-local-esxi-user-in-the-vsphere-host-client.html<br>
https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/assign-users-and-roles-for-an-esxi-host-in-the-vmware-host-client.html