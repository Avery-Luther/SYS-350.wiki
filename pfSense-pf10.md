This will be very similar to previous pfSense installs from my other tech-journals so I will be light on the screenshots and details. 
# Initial Configuration
## Interfaces
### WAN
IP: 192.168.3.20/24<br>
Gateway: 192.168.3.250
### LAN
IP: 10.0.17.2<br>
**NO DHCP**
## Host
Hostname: pf10

# Firewall rules
To change firewall rules go to Firewall -> Rules in the top bar of the pfSense web configurator. To make a rule, select the interface that you want the rule to apply to, then add. The order of the rules is top to bottom. Make sure to select both save and apply when creating a new rule or changing the order.

# DHCP
When setting up DHCP, don't forget to add a DNS server and IP range that does not include any existing hosts. 
<img width="1207" height="805" alt="{D7C6C33C-500A-442C-82F9-9FC861E1DFE8}" src="https://github.com/user-attachments/assets/ca009d9d-12fc-4f2d-8355-f410e5a840cd" />
<img width="1203" height="797" alt="{621E0F20-A6F8-4A14-8FF4-E2321FC127E0}" src="https://github.com/user-attachments/assets/32d8ba92-80d0-44a6-9e80-993aa983a887" />

