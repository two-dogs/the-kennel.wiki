copy/paste and execute via terminal the indented below in order to gather system related output which may help in trouble shooting the issue you are having,

`sudo inxi -U && (date && inxi -c0 -Fzxxtcm5 && grep -Ei -B1 -A1 'warn|fail|error|critical' /var/log/syslog) >> ~/Documents/trouble-shoot-history.txt`

the file is located in your user area, at ~/Documents/trouble-shoot-history.txt , use a file-manager (caja/nemo/dolphin/etc) to locate and click to open, to share on channel follow directions here [http://goo.gl/y6Lk70](http://goo.gl/y6Lk70)