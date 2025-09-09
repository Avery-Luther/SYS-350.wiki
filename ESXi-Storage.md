# Managing Datastores
Datastores are the logical drives on the ESXi **host**. They are not the virtual hard drives that are on the VMs.
## Adding a Datastore
To add a datastore, go to the Storage tab on the sidebar, then select New datastore. For my environment, I am using just a VMFS datastore so I will select that then next.<br>
<img width="1278" height="781" alt="{1966CD2A-BA00-4A0D-95AE-44D351AEE4C7}" src="https://github.com/user-attachments/assets/2d692aff-5b90-4d01-bbb1-6a0e0cc6bd41" />
<br>
Create a name for the datastore, then select the disk or disks that you would like to be a part of this datastore.<br>
<img width="1278" height="848" alt="{2B0D5F36-3517-4081-9751-F5B91B29CAC8}" src="https://github.com/user-attachments/assets/8ea46893-ff2f-43ab-9511-5e10f29dd55e" />
<br>
For this datastore, I am going to use the full disk but that could be changed on this screen if needed.<br>
<img width="1281" height="824" alt="{96E8E9D5-9EDB-45AE-8BEB-DD1CE937608F}" src="https://github.com/user-attachments/assets/cf9fa1f2-beaa-4560-a5b2-4e50408a26b4" />
<br>
Review the summary then click finish.<br>
## Renaming a Datastore
To rename a datastore, right click it then select rename. <br>
<img width="1285" height="815" alt="{6CF0616B-9469-49AD-A7F6-BA749A994C69}" src="https://github.com/user-attachments/assets/67b8a9c5-364d-4ba6-b260-b992784c750d" />

# Using Datastores
To use a datastore, go to the storage tab, then select the datastore that you would like to use, then select datastore browser. From here you can upload, move, download, and delete files and directories. <br>
<img width="1266" height="841" alt="{D7E62D45-3C6B-4F8B-B952-3B664998147A}" src="https://github.com/user-attachments/assets/d16f18b1-1af8-4979-b8d1-4173376f12a9" />
