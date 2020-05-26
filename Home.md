## Linux

1. Download source code
```bash
sudo apt install git
git clone --depth 1 https://github.com/hirschmann/nbfc.git ~/Downloads/nbfc
```
2. Install mono (used to build the program)
https://www.mono-project.com/download/stable/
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
7. _(optional)_ Add `nbfc.exe` to PATH. Copy `nbfc/Linux/nbfc` into `/opt/nbfc/bin/` and  Add `/opt/nbfc/bin` to PATH, so you can call `nbfc` from anywhere. (Please use quotes if your command has more than one word arguments. ex: `nbfc 'set -a'` )
1. Select a config: `nbfc config --apply "name of a config file without extension"`. Config files location: `/opt/nbfc/Configs`

```bash
sudo apt install git
git clone --depth 1 https://github.com/hirschmann/nbfc.git ~/Downloads/nbfc
# Build NBFC
sudo mkdir /opt/nbfc
sudo cp -r ~/Downloads/nbfc/Linux/bin/Release /opt/nbfc/
sudo cp ~/Downloads/nbfc/Linux/{nbfc.service,nbfc-sleep.service} /etc/systemd/system/
sudo systemctl enable nbfc --now
cd /opt/nbfc
mono nbfc.exe config --apply "Config file name without extension"
mono nbfc.exe start
mono nbfc.exe status --all
```

The NBFC service will start automatically. You can use the [[NBFC CLI (nbfc.exe)|Command line interface]] to control it.  
If you want to completely disable the service, this article will be a good read: [systemd: Using units](https://wiki.archlinux.org/index.php/systemd#Using_units).