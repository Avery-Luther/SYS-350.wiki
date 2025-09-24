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