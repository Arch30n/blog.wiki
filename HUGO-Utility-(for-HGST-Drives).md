### Install on Debian Bullseye
Enable apt and dpkg :
```
sudo chmod 0755 /usr/bin/apt* /usr/bin/dpkg
```

Download and extract the package :
```
curl -JLO https://www.truenas.com/community/resources/hugo.203/download
unzip ./hugo-7.4.5.zip
```
Install dependencies :
```
sudo apt-get update
sudo apt-get -y install libncurses5 libncurses5-dev
```

Install Hugo :
```
sudo dpkg -i ./hugo/v7.4.5/HUGO-7.4.5.x86_64.deb
```

Disable apt and dpkg, then remove downloaded files :
```
sudo chmod 0644 /usr/bin/apt* /usr/bin/dpkg
rm -rf ./hugo*
```

### Uninstall
Enable apt and dpkg:
```
sudo chmod 0755 /usr/bin/apt* /usr/bin/dpkg
```

Uninstall Hugo :
```
sudo dpkg -r hugo
```

Uninstall dependencies :
```
sudo apt -y remove libncurses5 libncurses5-dev
sudo apt autoremove
```

Disable apt and dpkg :
```
sudo chmod 0644 /usr/bin/apt* /usr/bin/dpkg
```

### Usage, convert 512 to 4K sectors