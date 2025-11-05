# Installing HyperV
To install HyperV, open the Server Manager, then open Manage, Add Roles and Features. From here click through the installation wizard selecting Role or feature based installation, the server that you want to install, HyperV in the Server Roles menu and nothing in the features section. Once the installation is complete, restart the system and HyperV can be accessed under the tools section of the Server Manager.
# VM Networks
## Creating a Network
To create a VM network, select your target server, then select Action from the top bar, Virtual Switch Manager. If you are creating an isolated LAN network, select internal. For WAN networks, select external. Ensure that your switch is named. If your switch is external, select the correct network card. On our servers there are a fair few interfaces to choose from. To find the one that is actually the WAN interface, open the Network and Sharing Center, then click on your active adapter, then Properties. The name under "Connect using:" will be what you select in HyperV. Once complete ***Select either OK or Apply*** as the server will not automatically save any changes until you do so.<br>
Now that the main interface is forwarded to HyperV, you need to reset your address for your hypervisor. Go into the network adapters and change the IP for the external interface to the static one. In my case I changed HyperV-WAN network's IP from DHCP to statically be the Super Micro's assigned 192.168.3.210. 
# Managing VMs
## Creating VMs
To create a VM, open the HyperV Manager from the tools tab of the Server Manager then select the server that you want to make a VM on. Selecting the server from the left tab is important as you will not get the option to create a VM without selecting one. From the top menu open Action, New, Virtual Machine. Specify a name then continue. If your guest OS is 32 bit use a Gen 1 VM, otherwise use Gen 2. Continue with the wizard changing options as needed. Once complete, ***DO NOT POWER ON THE VM***. Depending on your guest operating system there are more settings that you need to change. Select your new VM from the center menu then from the top select Action, Settings. Under the security tab of the settings menu, disable secure boot (Secure boot breaks Most Linux distros and our Windows 11 image). If you are running Windows 11, enable TPM or face the wrath of Microsoft's arbitrary changes to system requirements. 
## Creating Linked Clones
To create a linked clone, start by making a base VM image. Ensure that your system is shutdown and you have a snapshot taken before continuing. Find the base VM's VHD, then set it to Read Only in its properties. Go back to HyperV then go to Action, New, Hard Disk. Follow through the process ensuing that you use a VHD and select the differencing disk type. Finally create a new VM with the same exact settings as the base VM but use the new differencing VHD for its disk. 

## Powershell
There are many commandlets for creating and managing HyperV VMs. Here are some of the useful ones that I have used in my labs. Full documentation is available [here](https://learn.microsoft.com/en-us/powershell/module/hyper-v/?view=windowsserver2025-ps)
|Commandlet                | Description and Uses                     | Flags                                                        |
|--------------------------|------------------------------------------|--------------------------------------------------------------|
| Start-VM                 | Starts a VM                              | -Name *VMName*                                               |
| Stop-VM                  | Stops a VM                               | -Name *VMName*                                               |
| Checkpoint-VM            | Creates a VM snapshot or "CheckPoint™"   | -Name *VMName* -SnapshotName *SnapshotName*                  |
| Connect-VMNetworkAdapter | Changes a VM's network adapter's network | -VMName *VMName* -SwitchName *SwitchName*                    |
| Get-VM                   | Gets a VM object                         | -Name *VMName*                                               |
| Get-VHD                  | Gets a VHD object                        | -Path *FilePath*                                             |
| New-VHD                  | Creates a new VHD File                   | -Path *TargetPath* -ParentPath *PathOfAParent* -Differencing |
| New-VM | Creates a new VM | -Name *NewVMName* -MemoryStartupBytes *MemorySizeInBytes* or *\#\#\#\#MB* -Generation (1 or 2) -VHDPath *VHDPath*|
| Set-VM                   | Changes a VM's settings                  | -Name *VMName* -ProcessorCount *NumberOfCPUs*                |
| Set-VMFirmware           | Changes the firmware settings of a VM    | -VMName *VMName* -EnableSecureBoot (On/Off)                  |
