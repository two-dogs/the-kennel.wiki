### Bumblebee
you have hybrid intel/nvidia graphics, review the links below for installation and process information, also, the package 'bumblebee' is currently available in the 'trusty' and 'saucy' repo, otherwise the ppa method is still the way to go.
* http://bumblebee-project.org/
* https://wiki.ubuntu.com/Bumblebee
* https://github.com/Bumblebee-Project/Bumblebee/wiki/History-of-the-project

***
pilfered from https://wiki.ubuntu.com/X/Config/Resolution#Adding_undetected_resolutions
***
### xrandr/missing mode lines/resolution issues
1. Adding undetected resolutions
1. Due to buggy hardware or drivers, your monitor's correct resolutions may not always be detected. For example, the EDID data block queried from your monitor may be incorrect.

1. If the mode already exists, but just isn't associated for the particular output, you can add it like this:

1. $ `xrandr --addmode S-video 800x600`
1. If the mode doesn't yet exist, you'll need to create it first by specifying a modeline:

1. $ `xrandr --newmode <Mode``Line>`
1. You may create a modeline using the gtf or cvt utility. For example, if you want to add a mode with resolution 800x600 at 60 Hz, you can enter the following command: (The output is shown following.)

1. $ `cvt 800 600 60`
1. # 800x600 59.86 Hz (CVT 0.48M3) hsync: 37.35 kHz; pclk: 38.25 MHz
1. Modeline "800x600_60.00"   38.25  800 832 912 1024  600 603 607 624 -hsync +vsync
1. Then copy the information after the word "Modeline" into the xrandr command:

1. $ `xrandr --newmode "800x600_60.00"   38.25  800 832 912 1024  600 603 607 624 -hsync +vsync`
1. After the mode is entered, it needs to be added to the output using the --addmode command as explained above.

***

ref: 
* https://wiki.ubuntu.com/X/Config/Resolution#Adding_undetected_resolutions
* http://www.arachnoid.com/modelines/

fyi, 
* i always thought the order shown was confusing, so, the logical steps are, line #8 , #12/#6, #4
* if all went well you will see your new modeline shown via the terminal execution of `xrandr`
* and lastly, you dont see **sudo** anywhere above in terminal commands, **you dont need it**.

***
### GUI
* IRC=internet relay chat, some server and some channel.
* **GUI**=graphical user interface
* CLI/Terminal=non graphical interface
* MINT-OS=Mint operating system/s(mate/cinnamon/kde/xfce...etc)

When using Mint the **best experience** and the one closest to Windows/Mac **is via GUI**, when you are asked for output/data/info in the help channel (#linuxmint-help) chances are the output is requested via terminal, the reason for CLI output being requested has more to do with ease of providing the needed output in a IRC setting.
Dont allow someone to offer you an answer to a question which is exclusively CLI. **Ask for the GUI method**, the point of the desktop is to be easy and user friendly.

Given a choice prefer GUI, as a kde user **i expect a GUI for the majority of the work i expect to do.**
**CLI has a purpose**, and one finds those times where CLI works best.

***

