when you want to make changes to the file system and you get an error about '**not sufficient permission...**' you are being told that the 'user' logged in and using the file-browser does not have sufficient permission to perform the task.

so, this is **what you do**, depending on your **desktop**, mine is **kde**, i use '**dolphin**' file-browser, on **cinnamon** it would be '**nemo**' and on **mate** one would use '**caja**', i will use my browser for some of the examples;

**kdesu and kdesudo** are specific to **kde** desktop and mean open as superuser, **gksu** is equivalent to kdesu/kdesudo and  is used with **cinnamon and mate**.

open a **terminal** and execute: **kdesudo dolphin**

or use **alt-f2** to open the **runner**, krunner in kde, for **mate** desktop enter: **gksu caja**

a **cinnamon** user would enter: **gksu nemo**

one last thing, consider **super user dangerous and unforgiving**, don’t make mistakes or changes you cant reverse, given a choice between file delete and trash, choose trash, **trash does not disappear immediately**, **delete is immediate**.

have fun,

Two_Dogs