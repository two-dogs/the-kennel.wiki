option-1, 
copy/paste and execute `via terminal` the indented below in order to gather **_system related output_** which may help in trouble-shooting the issue you are having,

`sudo inxi -U && (date && inxi -c0 -Fzxxtcm5 && grep -B1 -A1 -Ei 'warn|fail|error|critical' /var/log/syslog && date) >> ~/Documents/trouble-shoot-history.txt`
***
[https://raw.githubusercontent.com/two-dogs/the-kennel/master/system-sniff](https://raw.githubusercontent.com/two-dogs/the-kennel/master/system-sniff)

option-2, 
copy/paste and execute `via terminal` the indented below in order to gather **_xorg/X11/graphics output_** which may help in trouble shooting the issue you are having,

`sudo inxi -U && (date && inxi -c0 -MSsGxx && grep -B1 -A1 -Ewi 'kernel|conf|WW|EE' /var/log/Xorg.0.log && date) >> ~/Documents/trouble-shoot-history.txt`
***

option-3, 
copy/paste and execute `via terminal` the indented below in order to gather **_session/desktop/userspace output_** which may help in trouble-shooting the issue you are having,

`sudo inxi -U && (date && inxi -c0 -MSGsxx && grep -Ei 'error|fail' ~/.xsession-errors && date) >> ~/Documents/trouble-shoot-history.txt`
***

option-4, 
copy/paste and execute `via terminal` the indented below in order to gather **_installation/apt/aptitude/apt-get/synaptic/package-manager/software-manager/software-sources errors/glitches/history_** which may help in trouble shooting the issue you are having,

`sudo inxi -U && (date && inxi -c0 -Sr && grep -Ei 'setting up|configuration|removing|err|fail|log started|log ended' /var/log/apt/term.log && date) >> ~/Documents/trouble-shoot-history.txt`
***


### option-5
the file _**`trouble-shoot-history.txt`**_ output from the above execute/s is located in your user area, at `~/Documents/trouble-shoot-history.txt` , use a file-manager (`caja/nemo/dolphin/etc`) to locate and click to open, to share the info/output in chat copy/paste the information/output to http://pastie.org or http://dpaste.com or what ever pastebin you prefer and share the link.