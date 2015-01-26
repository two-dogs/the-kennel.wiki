option-**system**, 
copy/paste and execute `via terminal` the indented below in order to gather **_system related output_** which may help in trouble-shooting the issue you are having, the "To Share" instructions are at the bottom of the page.

`sudo inxi -U && (date && inxi -c0 -Fzxxtcm5 && grep -B1 -A1 -Ei 'fail|error|critical' /var/log/syslog && date) > ~/trouble-shoot-history.txt | echo "Done, the log has been saved to ~/trouble-shoot-history.txt"`
***

option-**xorg**, 
copy/paste and execute `via terminal` the indented below in order to gather **_xorg/X11/graphics output_** which may help in trouble shooting the issue you are having, the "To Share" instructions are at the bottom of the page.

`sudo inxi -U && (date && inxi -c0 -MSsGxx && xrandr && grep -B1 -A1 -Ewi 'kernel|conf|WW|EE' /var/log/Xorg.0.log && date && grep -Ei 'setting up|configuration|removing|err|fail|log started|log ended' /var/log/apt/term.log | grep -Ei 'nvidia|intel|fglrx') > ~/trouble-shoot-history.txt | echo "Done, the log has been saved to ~/trouble-shoot-history.txt"`
***

option-**userspace**, 
copy/paste and execute `via terminal` the indented below in order to gather **_session/desktop/userspace output_** which may help in trouble-shooting the issue you are having, the "To Share" instructions are at the bottom of the page.

`sudo inxi -U && (date && inxi -c0 -MSGsxx && grep -Ei 'error|fail' ~/.xsession-errors && date) > ~/trouble-shoot-history.txt | echo "Done, the log has been saved to ~/trouble-shoot-history.txt"`
***

option-**packages**, 
copy/paste and execute `via terminal` the indented below in order to gather **_installation/apt/aptitude/apt-get/synaptic/package-manager/software-manager/software-sources errors/glitches/history_** which may help in trouble shooting the issue you are having, the "To Share" instructions are at the bottom of the page.

`sudo inxi -U && echo "Please wait...." ; (date && inxi -c0 -Sr && grep -Ei 'setting up|configuration|removing|err|fail|log started|log ended' /var/log/apt/term.log | tail --lines=30 && echo "errors-found-begin" && sudo apt update | grep -Ei 'fail|404' ; echo "errors-found-end" && date ) > ~/trouble-shoot-history.txt && echo "Done, the log has been saved to ~/trouble-shoot-history.txt"`
***
option-**networking**, gathers basic networking data with privacy switch (-z) and looks for network-manager running, the "To Share" instructions are at the bottom of the page.

`sudo inxi -U ; (date ; inxi -c0 -z -Nnxx ; dig google.com ; echo locate NM start ; ps -e |grep -i network ; echo locate NM end ; date) > trouble-shoot-history.txt && echo "Done, the log has been saved to ~/trouble-shoot-history.txt"`


***

option-**dns** , [**how is my general network-dns state according to some Berkeley.edu smart heads**](http://netalyzr.icsi.berkeley.edu/cli.html) and if you are wondering why via cli? my web-browser wont run the test, yours should not either, its java, and you dont want a _java_ capable web-browser, google why.

> another nice tool for dns performance is https://code.google.com/p/namebench/ and can be installed via package-manager(synaptic), search for and install 'namebench'.

***
option-**drives** , the "To Share" instructions are at the bottom of the page.

`sudo inxi -U ; (sudo parted -l && lsblk -fm && inxi -c0 -Rduplo) > ~/trouble-shoot-history.txt && echo "Done, the log has been saved to ~/trouble-shoot-history.txt"`

***
option-**grub**, the command shown below would look for grub in /dev/sd**a** the typical location, if you know grub to be placed elsewhere then change the command below to suit, ie: /dev/sd**b** etc, if grub is located as expected the output should include **GRUB** , a nice tool to keep around is found at http://sourceforge.net/p/boot-repair/home/Home/ , with the tool you wont ever have to be forced into a 'install/re-install' simply because of a damaged/missing grub , the "To Share" instructions are at the bottom of the page.

`(sudo dd bs=512 count=1 if=/dev/sda 2>/dev/null | strings) > ~/trouble-shoot-history.txt && echo "Done, the log has been saved to ~/trouble-shoot-history.txt"`

***


### **To Share**:
the file _**`trouble-shoot-history.txt`**_ output from the above executed is located in your user area(/home/your-user-name/..), at `~/trouble-shoot-history.txt` , and to share the current content you need to do two things, first install the method to share the output, this only needs to be done once unless you remove the package later;

`sudo apt install gist` 

 and to share the content;

`gist-paste ~/trouble-shoot-history.txt`

you should get a link to a web page and you want to share the link.

to view the content use a file-manager (`caja/nemo/dolphin/etc`) to locate and click to open, an alternate method to share the the file content is use http://pastie.org or http://dpaste.com or what ever pastebin you prefer.