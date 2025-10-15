Pyvmomi is the Python SDK for the vCenter API. Here is the basic setup for a connection to the server that also pulls the server information:
```
from pyVim.connect import SmartConnect
import getpass
import ssl

passw == getpass.getpass()
s.verify_mode = ssl.CERT_NONE
si = SmartConnect(host=*VCENTERUSERNAME*, user="VCENTER USERNAME*, pwd=passw, sslContext=s)
print(si.content.about)
```
from here you can use the [[Managed Object Browser | vCenter#the-managed-object-browser]] to find useful objects and methods to utilize in your program.