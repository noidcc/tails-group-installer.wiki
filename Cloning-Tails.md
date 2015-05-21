We will use Tails Installer to clone system. It has a cli that allows launching cloning with following parameters:

`liveusb-creator -u - n --clone -P -m -x`    
This has not been tested succesfully by the moment.  

**Pre:** We have a usb devices with at least 4GB capacity
**Post:** We have cloned Tails in the device unattended

**Algorism:**  

1. Initial check of devices of host computer.

* Ask for device_n.
* Mount device
* Run liveusb
 

 
