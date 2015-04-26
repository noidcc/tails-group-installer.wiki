## Installation and persistence
### tails-addtional-install

Tails allows to install packages available in Debian. As far as the system image can't be modified the installation must be done each time Tails boot. (Link)
Icedove route through Tor must be enabled configuring it's proxy to: `SOCKS5, 127.0.0.1, 9061`  
Complete info in [Tails: stream-isolation](https://tails.boum.org/contribute/design/stream_isolation/)

### dotfiles

In order to keep configuration upon reboot, profile folder must be added to `dotfiles` folder and it will linked to home on reboot. In that case the folder its `.icedove` and contains a profile folder whoose name it's `randomstring.default` and a `profile.ini` file which define some variables and contains the path of profile folder.

`[General]`  
`StartWithLastProfile=1`  

`[Profile0]`  
`Name=default`  
`IsRelative=1`   
`Path=randomstring.default`  

## Profile folder and its contents

Icedove (as Thunderbird) creates a profile folder for each user. Full contents of profile folder can be found here: [Thunderbird profile contents](http://kb.mozillazine.org/Files_and_folders_in_the_profile_-_Thunderbird)  

Files important to account configuration and that we must modify are:  
`adressbook.mab` -> contains address added.  
`signons.sqlite` -> contains encrypted logins  
`k3.db`-> contains key used to encrypt logins in signons.sqlite.  


### addressbook.mab
