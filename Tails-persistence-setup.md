We need to configure persistence in other removable devices than the one Tails has boot of. From documentation:

_tails-persistence-setup actually knows how to set up persistence on arbitrary devices, thanks to command-line options. Therefore, brave and advanced users can prepare their store their persistent data wherever they want, but this is not something we will actively support and document beyond the bare minimum (--help and manpage)._  

## Related command line options:
### From the man page:
   `--force`  
      Make some sanity checks non-fatal  
   `--override-liveos-mountpoint` 
      Mountpoint of the Tails system image  
   `--override-boot-device`
       The UDI of the physical block device where Tails is installerd, e.g. /org/freedesktop/UDisks/devices/sdb  
   `--override-system-partition` 
       The UDI of the partition where Tails is installed, e.g. /org/freedesktop/UDisks/devices/sdb1  
   `--step` 
Specify once per wizard step to run. Steps are: bootstarp, configure, delete.  
### From de --help command.  
`--passphrase` 
Unsupportre. Developers only.

### Possible commad to create persistence in other volumes.  
`tails-persistence-setup --force --override-boot-device /org/freedesktop/UDisks/devices/sdc --override-system-partition /org/freedesktop/UDisks/devices/sdc1 --passphrase [Passphrase] --step bootsrap`  

Results:  
- Launches Setup  
- Asks for Passphrase ignoring passphrase passed in command  
- Fails with warning: "Failed org.freedesktop.UDisks.Error.PermissionDenied: Not Authorized"  
