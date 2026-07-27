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
tolls/postinstall
``` 
After logging out and re-logging in the venv is active. Since I have activated lib.orb with the skyfield library I had to install skyfield first and then start smarthomeNG:
```
python3 tools/fetch_skyfield_data.py
python3 bin/smarthome.py
```

## Optional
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

