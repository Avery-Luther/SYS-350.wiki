# vSwitches
## Creating a vSwitch
To create a vSwitch there are two steps. First you need to make the vSwitch itself, then you have to create one or more port groups for your switch. <br>
To create a vSwitch, go to Networking on the side bar, then Virtual Switches on the top. From here, select Add standard virtual switch.
<img width="1280" height="818" alt="{0BD71F07-1B43-4E25-8860-A61F1F91EE61}" src="https://github.com/user-attachments/assets/c5310437-2d15-4408-b855-6a705424de17" /><br>
Remove the uplink for an internal network. If this were a WAN network or anything where you would want to create an outside connection, you would define an uplink port here. Name your vSwitch then click add.<br>
Next go to port groups then click Add port group. Name your port group, then select your previously created virtual switch. <br>
<img width="1280" height="824" alt="{3AC8852A-A765-476A-B59A-4DFBE2C5EA08}" src="https://github.com/user-attachments/assets/09e69408-33dd-49c5-970a-1c648003015c" />
