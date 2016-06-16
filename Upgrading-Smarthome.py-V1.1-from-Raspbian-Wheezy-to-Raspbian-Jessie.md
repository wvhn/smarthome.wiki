There are some warnings to be found in different forums. You should not upgrade a working Raspbian installation to a new distribution if you don't know exactly what you are doing.

A new Raspberry Pi 2, a certain curiosity and an outlook to benefit from improved accessability of GPIO via Python scripts have made me ignore all warnings - after having made a backup !!

An excellent German manual can be found here: 
https://www.elektronik-kompendium.de/sites/raspberry-pi/2005051.htm. 
Therefore I am giving only a rough summary over the necessary steps and some workarounds I had to do.

First there are some preparations to be made in order to ensure that no damaged packages are left on the system. After that, the package sources need to be updated. Otherwise the procedure will not use the new distribution:

    sudo nano /etc/apt/sources.list

Enter the following line and put comment marks '#' at the beginnig of all others:

    deb http://mirrordirector.raspbian.org/raspbian/ jessie main contrib non-free rpi

Then the old package sources need to be removed from "/etc/apt/sources.list.d/".

    sudo rm -f /etc/apt/sources.list.d/*

Create a new file 

    sudo nano /etc/apt/sources.list.d/raspi.list

and enter the following code:

    deb http://archive.raspberrypi.org/debian jessie main ui

Now update the package lists: 

    sudo apt-get update

and start upgrading the packages:

    sudo apt-get upgrade

If everything works fine be happy. In my case, the upgrade process stopped because the public key for the signed packages was not available.

    W: GPG error: http://archive.raspberrypi.org jessie Release: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 82B1XXXXXXXXXXXX

The solution is described here: http://ccm.net/faq/809-debian-apt-get-no-pubkey-gpg-error

    gpg --keyserver pgpkeys.mit.edu --recv-key  82B1XXXXXXXXXXXX
    gpg -a --export 82B1XXXXXXXXXXXX | sudo apt-key add -

while '82B1XXXXXXXXXXXX' needs to be replaced by the PUBKEY identification from the error message.
If no further error messages occur, start the distribution upgrade:

    sudo apt-get dist-upgrade

In my setup, the owserver components caused an error again:
    dpkg: error processing archive /var/cache/apt/archives/owfs-common_2.9p8-6_all.deb (--unpack):
 trying to overwrite '/usr/share/man/man5/owfs.5.gz', which is also in package owserver 2.9p1-1.0

There are several solutions to be found on the net to force the installation. I deleted the owserver packages 
    sudo rm "/var/cache/apt/archives/owserver_2.9p8-6_armhf.deb"
    sudo rm "/var/cache/apt/archives/owfs-common_2.9p8-6_all.deb"
and installed all other packages with
    sudo dpkg -i /var/cache/apt/archives/*.deb
 