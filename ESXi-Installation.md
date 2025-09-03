To install ESXi, I began by putting the ISO file onto my favorite USB utility [[ventoy | https://www.ventoy.net]] which allows me to host many bootable ISOs on one USB drive by copying the file onto a volume on the drive. After that, I inserted the drive into the server then connected to the server's IPMI interface. An IPMI interface is a remote system that allows me to manage the server at a hardware level remotely. It almost feels like accessing a remote VM on a hypervisor except it's real hardware. To access it I simply went to my assigned IP address on a web browser and logged in using my credentials. Once there I could access the iKVM management interface under the remote control menu. <br>
<img alt="{4A803E40-9484-4357-9CDD-E6B1E17DF4EA}" src="https://github.com/user-attachments/assets/cd863cbf-5335-4359-bf37-dc04a98a25a8" />

Once there I could turn the server on, then when promoted boot to USB. I then followed through the ESXi installation following the instructions on screen. I installed ESXi on the smaller 512GB drive as instructed. Once done I removed the USB drive and hit enter to reboot the system leaving me at this screen.<br>
<img width="893" height="679" alt="{E085CC2A-4687-4D18-BB10-297DF3A67E87}" src="https://github.com/user-attachments/assets/9519ecde-d83f-46ec-8b01-876b4fdeb3c6" />

After logging into the web-console, I made sure to uncheck the spyware box. <br>
<img width="576" height="406" alt="{40114A3C-2D36-4C8D-A964-5508573C2C55}" src="https://github.com/user-attachments/assets/66ed34cd-7052-442b-893b-69b142122f7f" />

ESXi is successfully installed! I did skip a few steps though. I need to change all of the IP settings. I hit F2, then selected configure management network, then IPv4 configuration. I set the following IP settings. <br>
<img width="810" height="602" alt="{C5605FA4-29B5-4F00-8076-7698888834F4}" src="https://github.com/user-attachments/assets/8dbbe4a4-2446-463c-874e-7df6347703f7" />

Then I moved on to DNS settings to change my hostname to super10. <br>
<img width="821" height="610" alt="{EAFF19AB-62DF-415F-863E-0AE595B79D46}" src="https://github.com/user-attachments/assets/f0568cd7-d4b8-42f9-86a9-18ac94761432" />

Then made sure that my DNS suffix was cyber.local. <br>
<img width="913" height="689" alt="{9839AB5B-71F3-4AD2-8E3D-E44866D43D41}" src="https://github.com/user-attachments/assets/ac7d06f4-9611-48f6-95f1-83456d573b97" />

With that done I restarted the management network. After that we can log into the correct IP and see that my hostname is correctly configured as per the deliverable requirements.<br>
<img width="1272" height="401" alt="{EDD0D6FA-EFAB-4543-8B00-43B3BFA147FD}" src="https://github.com/user-attachments/assets/7008b3f9-ab71-495a-89ab-dc599adaacc2" />
