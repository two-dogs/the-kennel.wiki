When you want to make changes to the file system and you get an error about '**not sufficient permission...**' you are being told that the 'user' logged in and using the file-browser does not have sufficient permission to perform the task.

this is **what you do**, depending on your **desktop**;
* **kde** use      '**dolphin**'
* **cinnamon** use '**nemo**'
* **mate** use     '**caja**'
* **xfce** use '**thunar**'

**kdesu and kdesudo** are specific to **kde** desktop and mean open as superuser, 
**gksu** is used with **cinnamon and mate** and is equivalent to kdesu/kdesudo.

open a **terminal** and execute;
* using kde, 
`kdesudo dolphin`

* using mate, 
`gksu caja`

* using cinnamon, 
`gksu nemo`

* using xfce,
`gksu thunar`

one last thing, consider **super user dangerous and unforgiving**, don’t make mistakes or changes you cant reverse, given a choice between file delete and trash, **choose trash**, **trash does not disappear immediately**, **delete is immediate**.

have fun,

Two_Dogs

ref: https://help.ubuntu.com/community/RootSudo#Graphical_sudo 
ref: mint users can use root account, the first admin-user account password is root-pass.