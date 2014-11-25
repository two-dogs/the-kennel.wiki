

`sudo inxi -U && (date && inxi -c0 -Fzxxtcm5 && grep -Ei -B1 -A1 'warn|fail|error|critical' /var/log/syslog) >> ~/Documents/trouble-shoot-history.txt`

to share on channel, follow directions here [http://goo.gl/y6Lk70](http://goo.gl/y6Lk70)