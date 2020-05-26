## Linux 

1. Download source code
```bash
sudo apt install git
git clone --depth 1 https://github.com/hirschmann/nbfc.git ~/Downloads/nbfc
```
2. [Install](https://www.mono-project.com/download/stable/) mono (used to build the program).
Choose `mono-complete` package. For Arch-based distros: `sudo pacman -S mono`

3. Run build script
```bash
cd ~/Downloads/nbfc
./build.sh
```
Expected result: "Build succeeded", no errors, [some ](https://github.com/hirschmann/nbfc/issues/56#issuecomment-181818730) warnings occured due to missing stuff that are needed for build on Windows.

4. Copy built files to `opt`
```bash
sudo mkdir /opt/nbfc/
sudo cp -r ~/Downloads/nbfc/Linux/bin/Release /opt/nbfc/
```
5. Copy NBFC services to `/etc/systemd/system/`
```bash
sudo cp ~/Downloads/nbfc/Linux/{nbfc.service,nbfc-sleep.service} /etc/systemd/system/
```
6. Enable a service to be started on bootup and start immediately
```bash
sudo systemctl enable nbfc --now
```
7. _(Optional)_ Add `/opt/nbfc` to PATH, so you can call `nbfc.exe` from anywhere. [Tutorial](https://linuxize.com/post/how-to-add-directory-to-path-in-linux/)

8. Apply a config. Config files location: `/opt/nbfc/Configs`
```bash
cd /opt/nbfc
mono nbfc.exe config --recommend # List configs which may work for your device
mono nbfc.exe config --list # List all available configs
mono nbfc.exe config --apply 'name of a config file without extension'
```

9. Start NBFC and check status
```bash
mono nbfc.exe start
mono nbfc.exe status --all
```

### Notes
* The NBFC service will start automatically. You can use the [[NBFC CLI (nbfc.exe)|Command line interface]] to control it.  
* If you want to completely disable the service, this article will be a good read: [systemd: Using units](https://wiki.archlinux.org/index.php/systemd#Using_units).