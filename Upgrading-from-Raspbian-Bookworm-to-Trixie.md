## OS Upgrade
Since the release of smarthomeNG v1.12, the recommended Python version is Python3.13. This comes with Raspbian 13 (Trixie) so it makes sense to move to the new OS version. An inplace upgrade is officially not recommended but until now the upgrades have been running well. So I gave it a try.

After making a **backup(!)** I followed [this instruction](https://forums.raspberrypi.com/viewtopic.php?t=392376) and discovered again that `apt autormove` kills sone packages required for booting. Therefore I skipped all autoremove commands and cleaned unused packages manually after the upgrade procedure. So  instead of points 3. and 4. of the instruction, I just entered
```
sudo apt update
sudo apt full-upgrade -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confnew" --purge
```
I also skipped the installation of the GUI (point 5.)

The upgrade replaced python3.11 by python3.13  but python3.9 was still there which I had kept during a former upgrade. To allow smarthomeNG to create the correct virtual python environment I deleted it:
```
sudo apt purge libpython3.9-minimal
```
This will delete python3.9-minimal as well due to the dependency.

## SmarthomeNG Activation
First of all we need to stop smarthome if it is running (started again by systemd during upgrade / should probably be better to disable the service before upgrading). Then we need to create the new virtual environment (venv):
```
cd /usr/local/smarthome
tools/postinstall
``` 
After logging out and re-logging in the venv is active. Since I have activated lib.orb with the skyfield library I had to install skyfield first and then start smarthomeNG:
```
python3 tools/fetch_skyfield_data.py
python3 bin/smarthome.py
```

## Optional Sources Modernization
The raspbian sources have got a new format. I changed the sources files with the command
```
sudo apt modernize-sources
```
It is important that the file `/etc/apt/sources.list.d/raspi.sources` contains the line
```
Signed-By: /usr/share/keyrings/raspberrypi-archive-keyring.pgp
```
So I changed the file accrodingly. If the keyring is not available it must be installed with 
```
sudo apt install raspberrypi-archive-keyring
```

## Clean up
It seems that the packages `raspberyypi-bootloader`, `raspberrypi-kernel` and `libraspberrypi0`are crucial for booting. The upgrade has obviously not replaced them by `raspi-firmware` but apt shows them as subject to autoremove. Since I dont't expect new features on my old Pi I left the firmware unchangend und marked the packages as "manual" in order to protect them against autoremove: 
```
sudo apt-mark manual raspberyypi-bootloader raspberrypi-kernel libraspberrypi0
```
I was not sure about `telnet`. So I marked this as manual, too. Then I did 
```
sudo apt autoremove
```
and the Pi successfully rebooted afterwards. 

## Fix sudo Authentification 
After the upgrade all `sudo`commands were awfully slow. It took around 28 seconds for the password request to appear. ChatGPT guided me through the analysis and we found out that authentication was bound to winbind in `/etc/pam.d/common-auth` and `/etc/nsswitch.conf`. Removing winbind from nsswitch.conf and putting a hashtag in front of the respective line in common-auth solved the problem. Since the Pi is not a member of a Windows Domain, SAMBA does not need winbind and I removed it.
```
sudo systemctl disable --now winbind
sudo apt remove winbind
```