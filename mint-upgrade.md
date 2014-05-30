To upgrade mint, see;
* http://community.linuxmint.com/tutorial/view/2

**to install LM-17-Stable via direct download**
* http://ftp.heanet.ie/pub/linuxmint.com/stable/17/

**to install LM-17-RC via torrent**
* http://torrents.linuxmint.com/

**to upgrade lm-16-mate to lm-17-mate via dist-upgrade (the not recommended method that works for some),  best done if you dont have ppa/s added or if added ppa/s have a 'trusty' distro already included, if you dont understand any of the above then better not to go on, there be dragons.**

* via terminal execute `inxi -r` the output file/s shown are where changes (as in location of files and their names) need to be made,
 
* where 'petra' is located/shown needs to change to 'qiana'
* and where 'saucy' is located/shown needs to change to 'trusty'

* once the above changes have been made re-run `inxi -r` and insure the files look correct as per the above instructions.

* now you are ready for a 'dist-upgrade', i recommend using 'aptitude' with the 'safe-upgrade' option
* via terminal execute `sudo aptitude update && sudo aptitude safe-upgrade`
* unless you are absolutely sure you want to keep the old configuration/s for all asked requests to change i recommend allowing the change to the new config, the default is to keep the old, so you need to answer with a 'Y' to 'change to provider....' in most cases.
* after reboot once the upgrade is complete then upgrade again via updater(the gui) 