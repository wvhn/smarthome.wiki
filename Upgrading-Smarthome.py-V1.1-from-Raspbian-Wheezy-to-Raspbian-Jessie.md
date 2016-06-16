There are some warnings to be found in different forums. You should not upgrade a working Raspbian installation to a new distribution if you don't know exactly what you are doing.

A new Raspberry Pi 2, a certain curiosity and an outlook to benefit from improved accessability of GPIO via Python scripts have made me ignore all warnings - after having made a backup !!

An excellent German manual can be found here: https://www.elektronik-kompendium.de/sites/raspberry-pi/2005051.htm

First there are some preparations to be made in order to ensure that no damaged packages are left on the system. After that, the package sources need to be updated. Otherwise the procedure will not use the new distribution:

    sudo nano /etc/apt/sources.list

enter the following line and put a comment mark at the beginnig of all others:

    deb http://mirrordirector.raspbian.org/raspbian/ jessie main contrib non-free rpi

Then old package source need to be removed from "/etc/apt/sources.list.d/".

    sudo rm -f /etc/apt/sources.list.d/*

Create a new file 

    sudo nano /etc/apt/sources.list.d/raspi.list

and enter the following code:

    deb http://archive.raspberrypi.org/debian jessie main ui

Now update the packages: 

    sudo apt-get update