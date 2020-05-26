## Linux

1. After you have built NBFC (see [[How to build NBFC|How-to-build-NBFC#build-on-linux]]), copy the files from `nbfc/Linux/bin/Release/` to `/opt/nbfc/`
1. To install the NBFC service, copy `nbfc/Linux/nbfc.service` and `nbfc/Linux/nbfc-sleep.service` into `/etc/systemd/system/`
1. To enable and start the service, open a terminal and type `systemctl enable nbfc --now`
1. _(optional)_ Copy `nbfc/Linux/nbfc` into `/opt/nbfc/bin/` and  Add `/opt/nbfc/bin` to PATH, so you can call `nbfc` from anywhere. (Please use quotes if your command has more than one word arguments. ex: `nbfc 'set -a'` )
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