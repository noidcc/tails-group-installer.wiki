Summary of questions to be resovled:  
## General
## Cloning Tails
Is there a way to clone directly without user interaction? Something like:
- detect devices  
- ask for user to insert usb device and press Go.  
- detect new devices  
- clone directly in new device  
## First launch  
- as far as system image won't be modifed, but there are some issue's (Icedove addressbook import) that should be resolved at first launch, can dotfiles be used to create desktop lauchers?   
## GPG key pair creation
## GUI
## Icedove configuration
## Passphrase creation
## Liveusb-creator
## Ceremony
## Tails persistence setup  
Possible command line setup:  
`tails-persistence-setup --force --override-boot-device /org/freedesktop/UDisks/devices/sdc --override-system-partition /org/freedesktop/UDisks/devices/sdc1 --passphrase [Passphrase] --step bootsrap`  
Results:  
- Launches gui    
- Asks for Passphrase ignoring passphrase passed in command  
- Fails with warning: "Failed org.freedesktop.UDisks.Error.PermissionDenied: Not Authorized"  

## User data collection
