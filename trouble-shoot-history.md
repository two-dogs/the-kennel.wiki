### system
option-**system**, 
[go here.](https://github.com/two-dogs/the-kennel/blob/master/option-system.md)

***

### xorg
option-**xorg**, [go here](https://github.com/two-dogs/the-kennel/blob/master/option-xorg.md). 

***

### userspace
option-**userspace**, 
[go here.](https://github.com/two-dogs/the-kennel/blob/master/option-userspace.md), the "To Share" instructions are [here.](https://github.com/two-dogs/the-kennel/wiki/trouble-shoot-history#to-share).

***
### packages
option-**packages**,[go here, ](https://github.com/two-dogs/the-kennel/blob/master/option-packages.md), the "To Share" instructions are [here.](https://github.com/two-dogs/the-kennel/wiki/trouble-shoot-history#to-share).

***
### network
option-**network**, [go here for network help](https://github.com/two-dogs/the-kennel/blob/master/option-network.md)

***
### dns
option-**dns** , [**how is my general network-dns state according to some Berkeley.edu smart heads**](http://netalyzr.icsi.berkeley.edu/cli.html) and if you are wondering why via cli? my web-browser wont run the test, yours should not either, its java, and you dont want a _java_ capable web-browser, google why.

> another nice tool for dns performance is https://code.google.com/p/namebench/ and can be installed via package-manager(synaptic), search for and install 'namebench'.

***
### drives
option-**drives** , copy/paste and execute via terminal the indented below, the "To Share" instructions are [here.](https://github.com/two-dogs/the-kennel/wiki/trouble-shoot-history#to-share).

`sudo inxi -U ; (sudo parted -l && [ -d /sys/firmware/efi ] && echo "EFI boot on HDD" || echo "Legacy boot on HDD" && lsblk -fm && inxi -c0 -Rduplo) > ~/trouble-shoot-history.txt && echo "Done, the log has been saved to ~/trouble-shoot-history.txt"`

***
### grub

option-**grub**, the command shown below would look for grub in /dev/sd**a** the typical location, if you know grub to be placed elsewhere then change the command below to suit, ie: /dev/sd**b** etc, if grub is located as expected the output should include **GRUB** ,the "To Share" instructions are [here.](https://github.com/two-dogs/the-kennel/wiki/trouble-shoot-history#to-share).

`(sudo dd bs=512 count=1 if=/dev/sda 2>/dev/null | strings && [ -d /sys/firmware/efi ] && echo "EFI boot on HDD" || echo "Legacy boot on HDD") > ~/trouble-shoot-history.txt && echo "Done, the log has been saved to ~/trouble-shoot-history.txt"`

> option-**grub-repair** [look here for a simple tool that wont force you into a re-install of system]
(https://github.com/two-dogs/the-kennel/blob/master/option-grub-repair.md)

***


### **To Share**:
[follow the instructions here in order to share the file created.](https://github.com/two-dogs/the-kennel/blob/master/to-share.md)