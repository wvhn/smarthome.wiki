I am using the image installation for Smarthome.py V1.0 & SmartVisu V2.7 available from mknx (https://github.com/mknx/smarthome). The described upgrade procedure has been tested only with this installation.

There are some warnings to be found in different forums. You should not upgrade a working Raspbian installation to a new distribution if you don't know exactly what you are doing.

A new Raspberry Pi 2, a certain curiosity and an outlook to benefit from improved accessability of GPIO via Python scripts have made me ignore all warnings - **after having made a backup !!**

An excellent German tutorial can be found here: 
https://www.elektronik-kompendium.de/sites/raspberry-pi/2005051.htm. 
Therefore I am giving only a rough summary over the necessary steps and some workarounds I had to do.

As written in the tutorial there are some preparations to be made in order to ensure that no damaged packages are left on the system. After that, the package sources need to be updated. Otherwise the procedure will only update the existing Wheezy distribution:

    sudo nano /etc/apt/sources.list

Enter the following line and put comment marks '#' at the beginnig of all others:

    deb http://mirrordirector.raspbian.org/raspbian/ jessie main contrib non-free rpi

Then the old package sources need to be removed from "/etc/apt/sources.list.d/".

    sudo rm -f /etc/apt/sources.list.d/*

Create a new file 

    sudo nano /etc/apt/sources.list.d/raspi.list

and enter the following code:

    deb http://archive.raspberrypi.org/debian jessie main ui

Now update the packages: 

    sudo apt-get update && sudo apt-get upgrade

If everything works fine be happy. In my case, the upgrade process stopped because the public key for the signed packages was not available.

    W: GPG error: http://archive.raspberrypi.org jessie Release: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 82B1XXXXXXXXXXXX

The solution is described here: http://ccm.net/faq/809-debian-apt-get-no-pubkey-gpg-error.

    gpg --keyserver pgpkeys.mit.edu --recv-key  82B1XXXXXXXXXXXX
    gpg -a --export 82B1XXXXXXXXXXXX | sudo apt-key add -

installs the key while '82B1XXXXXXXXXXXX' needs to be replaced by the PUBKEY identification from the error message. Then re-start the upgrade. If no further error messages occur, start the distribution upgrade:

    sudo apt-get dist-upgrade

In my setup, the owserver components caused an error again:

    dpkg: error processing archive /var/cache/apt/archives/owfs-common_2.9p8-6_all.deb (--unpack): trying to overwrite '/usr/share/man/man5/owfs.5.gz', which is also in package owserver 2.9p1-1.0

There are several solutions to be found on the net to force the installation. I deleted the owserver packages 

    sudo rm "/var/cache/apt/archives/owserver_2.9p8-6_armhf.deb"
    sudo rm "/var/cache/apt/archives/owfs-common_2.9p8-6_all.deb"

and installed all other packages with

    sudo dpkg -i /var/cache/apt/archives/*.deb
 
If there are further error messages try 

    sudo apt-get -f install

Then check the installation with

    sudo dpkg --audit

and correct missing configurations with

    sudo dpkg --configure -a

Finally I removed / purged  two packages which still were showing errors and installed them again. Then I cleaned the installation and performed some tests described in the manual linked above.

After a reboot, Smarthome/Smartvisu is running again but with limited functionality. Install Ephem and some additional packages:
  
    sudo easy_install3 pip
    sudo apt-get -y install git-core unzip wget libawl-php php5-curl build-essential
    sudo su
    pip install ephem

Since the image version of Smarthome/Smartvisu is running with lighttpd as webserver I decided to leave the Apache2 package uninstalled. If you want to use Apache instead you have to re-configure it to run Smartvisu.

From here, we have the full functionality of Smarthome/Smartvisu again. The installation is reasonably lean. I compared the package list of Jessie light with the installed one and found no bigger useless packages. 

To avoid starting the GUI at boot up use

    sudo systemctl set-default multi-user.target

Now check the status of all running packages with

    sudo systemctl 

There are a few packages not yet controlled by systemd (marked with "LSB" in front of the service description:

                             LOAD   ACTIVE SUB       DESCRIPTION
    eibd.service             loaded active running   LSB: Start the eib daemon.
    kbd.service              loaded active exited    LSB: Prepare console
    networking.service       loaded active exited    LSB: Raise network interfaces.
    nmbd.service             loaded active running   LSB: start Samba NetBIOS nameserver (nmbd)
    ntp.service              loaded active running   LSB: Start NTP daemon
    owftpd.service           loaded active running   LSB: 1-wire FTP server
    owhttpd.service          loaded active running   LSB: Start the Tiny webserver for 1-wire control
    owserver.service         loaded active running   LSB: Start the Backend server (daemon) for 1-wire control.
    samba-ad-dc.service      loaded active exited    LSB: start Samba daemons for the AD DC
    smarthome.py.service     loaded active running   LSB: Start SmartHome.py
    smbd.service             loaded active running   LSB: start Samba SMB/CIFS daemon (smbd)

### Updating Smarthome.py to systemd control

To bring smarthome under control of systemd create a new .service file:

    sudo nano /etc/systemd/system/smarthome.service

and enter

    [Unit]
      Description=smarthome.py 
      daemon After=network.target  
    [Service]
      Type=forking
      ExecStart=/usr/bin/python3 /usr/smarthome/bin/smarthome.py
      User=admin
      PIDFile=/usr/smarthome/var/run/smarthome.pid
      Restart=on-abort  
    [Install]
      WantedBy=default.target

There are some modifications to be made to make smarthome write the PID file. These are listed in https://github.com/smarthomeNG/smarthome/pull/1/files. Since I have been upgrading from the "old" image, the folder structure and user is slightly different in my setup. So the path information in the above linked codes have to be changed from
"/usr/local/smarthome/bin/smarthome.py" to "/usr/smarthome/bin/smarthome.py" and the User from "User=smarthome" to
"User=admin".

To automatically start smarthome after boot-up type 

    sudo systemctl daemon-reload
    sudo systemctl enable smarthome.service

Since the new service is namend "smarthome" while the old one was "smarthome.py" I removed the old service from init by typing

    sudo insserv -r smarthome.py
    sudo update-rc.d smarthome.py disable


### Updating eibd to systemd control

The old init script has the parameters stored in "/etc/default/eibd":

    EIB_ARGS="--daemon --Server --Tunnelling --Discovery --GroupCache --listen-tcp"
    EIB_ADDR="0.0.1"
    EIB_IF="tpuarts:/dev/ttyAMA0"
    EIB_UID="admin"

and calls the eibd with these parameters. We change the file for usage with systemd:

    # /etc/default/eibd
    # Command line parameters for eibd using sytemd
    EIBD_OPTIONS="--daemon --Server --Tunnelling --Discovery --GroupCache --listen-tcp --eibaddr=0.0.1 tpuarts:/dev/ttyAMA0"

Then we create the new service file "/lib/systemd/system/eibd.service":

    # /lib/systemd/system/eibd.service
    [Unit]
      Description=EIB Daemon 
      After=network.target 

    [Service] 
      EnvironmentFile=/etc/default/eibd 
      ExecStart=/usr/bin/eibd --pid-file=/var/run/eibd/eibd.pid $EIBD_OPTIONS 
      Type=forking 
      PIDFile=/var/run/eibd/eibd.pid 
      User=admin

    [Install] 
      WantedBy=multi-user.target

To create the suitable permissions for eibd to write the PID file in the temporary folder /var/run/eibd  we create the file "/etc/tmpfiles.d/eibd.conf" and enter

    D    /var/run/eibd 0744 admin admin

At last we tell systemd to start eibd automatically at boot-up:

    sudo systemctl daemon-reload
    systemctl enable eibd.service 