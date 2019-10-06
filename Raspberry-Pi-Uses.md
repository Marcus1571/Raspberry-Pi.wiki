This page lists all the uses I found practical for the Raspberry Pi, they are all intended to be headless and 24/7:

## VPN on a Raspberry PI
### NordVPN
#### NordVPN Initial Installation
The list of commands to type in the terminal in succession to connect:
1. `sudo apt install openvpn`
2. `cd /etc/openvpn`
3. `sudo wget https://downloads.nordcdn.com/configs/archives/servers/ovpn.zip`
4. `sudo apt install ca-certificates`
5. `sudo apt install unzip`
6. `sudo unzip ovpn.zip`
7. `sudo rm ovpn.zip`
8. `cd ovpn_tcp` - For TCP or  `cd ovpn_udp` - For UDP
9. Use the following website to find the best server for you: https://nordvpn.com/servers/tools/
10. Test the public IP address before connecting: `curl ifconfig.co`
11. In this example we use a Spanish server with TCP: `sudo openvpn /etc/openvpn/ovpn_tcp/es79.nordvpn.com.tcp.ovpn`
12. Open a new terminal window and test the public IP address now that you are connected: `curl ifconfig.co`
13. To stop the VPN, go back to the first terminal window and press **CTRL + C**

#### Setting up NordVPN to start as a service at the boot
1. First, we will need to save our username and password in a file: `sudo nano /etc/openvpn/auth.txt`
2. In this file, add your username and password, both on separate lines:
```
username
password
```

3. Save and exit by pressing **CTRL + X**, then **Y** and lastly **ENTER**.
4. Copy the ovpn file you wish to use at startup, simplify its name as well. For example:

`sudo cp /etc/openvpn/ovpn_tcp/es79.nordvpn.com.tcp.ovpn /etc/openvpn/es79.conf`

5. Now let’s edit this new file:

`sudo nano /etc/openvpn/es79.conf`

6. In here you will need to edit one line.

Find: `auth-user-pass` Replace with: `auth-user-pass auth.txt`

7. Save and exit by pressing **CTRL + X**, then **Y** and lastly **ENTER**.
8. Lastly, we need to setup OpenVPN to autostart and to use our file. 
Enter the following line to edit our config: `sudo nano /etc/default/openvpn`

Find: `#AUTOSTART="all"`

Add above it: `AUTOSTART="es79"`

(Replace _es79_ with the file name that we just created)

9. Save and exit by pressing **CTRL + X**, then **Y** and lastly **ENTER**.
10. Reboot and the Pi by entering the following command: `sudo reboot`
11. Now test for IP leaks with either https://dnsleaktest.com/ or https://ipleak.net/

#### To check OpenVPN service status
`sudo systemctl status openvpn`


### PiVPN

http://www.pivpn.io/

https://www.comparitech.com/blog/vpn-privacy/raspberry-pi-vpn/


### Check public IP address via Bash

`curl ifconfig.co`

or

`host myip.opendns.com resolver1.opendns.com`

***

## Torrents

### Transmission Torrent Client

`sudo apt install transmission`

### Deluge Torrent Client

If, like me you are using an external drive, even more if it is an NTFS drive that relies on fuse and ntfg-3g, then you should first complete this procedure:

https://github.com/Marcus1571/Raspberry-Pi/wiki/Raspberry-Pi-Procedures#adding-an-entry-to-fstab-aka-how-to-ensure-your-ntfs-external-drive-loads-at-boot-and-not-right-after-boot

`sudo apt install deluged deluge-web deluge-console python-mako libtorrent-rasterbar-dbg python-attr-doc python-beaker python-mako-doc python-twisted-bin-dbg python-glade2 python-pampy python-wxgtk3.0`

`deluged`

`sudo pkill -i deluged`

`echo "<USERNAME>:<PASSWORD>:10" >> ~/.config/deluge/auth`

This one might not work, don't worry and carry on:

`deluge-console "config -s allow_remote True"`

```
deluged
deluge-web
```

Run the web interface:

`http://<IPADDRESS>:8112`

The web interface password by default is “deluge“

`sudo nano /etc/systemd/system/deluged.service`

```
[Unit]
Description=Deluge Daemon
After=network-online.target

[Service]
Type=simple
User=pi
Group=pi
UMask=007
ExecStart=/usr/bin/deluged -d
Restart=on-failure
TimeoutStopSec=300

[Install]
WantedBy=multi-user.target
```

CTRL + X then Y followed by ENTER

`sudo systemctl enable deluged.service`

`sudo nano /etc/systemd/system/deluge-web.service`

```
[Unit]
Description=Deluge Web Interface
After=network-online.target deluged.service
Wants=deluged.service

[Service]
Type=simple
User=pi
Group=pi
UMask=027
ExecStart=/usr/bin/deluge-web
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

`sudo systemctl enable deluge-web.service`

The entire procedure can be found more in details here: https://pimylifeup.com/raspberry-pi-deluge/

https://forum.deluge-torrent.org/viewtopic.php?f=7&t=48629&hilit=mount#p225413

***

## Pi-hole
https://pi-hole.net/

https://github.com/pi-hole/pi-hole/#one-step-automated-install

`curl -sSL https://install.pi-hole.net | bash`

Go here for updated lists: https://www.reddit.com/r/pihole/comments/bppug1/introducing_the/

The blocklist in the above article is this one:
`https://dbl.oisd.nl`

***

## IPFS (InterPlanetary File System)
### Overview
https://ipfs.io

What is IPFS: https://docs.ipfs.io/introduction/overview/

How IPFS Works (Overview): https://ipfs.io/#how

How IPFS Works: https://docs.ipfs.io/introduction/how-ipfs-works

### Installation
#### Table Setting
`sudo apt install golang`

Once those downloads finish, you'll need to set your GOPATH. In my setup, I created a "go" directory in my $HOME directory (aka ~/) and set that as my GOPATH:

```
cd ~/
mkdir go
echo 'export GOPATH=$HOME/go' >> ~/.profile
echo 'PATH="$HOME/go/bin:$PATH"' >> ~/.profile
source ~/.profile
```

Finally, you'll want to make sure you have Git installed on your system as well:

`sudo apt install git`

You should do a quick check on Go and Git with:

```
go version
git version
```

If they both return some output with version detail, then you're golden.

At this point, you should be all set with the pre-requisite installs. Let's get onto the good stuff.

#### Installing IPFS
To install IPFS, I actually don't recommend using their documentation. RPIs are ARM devices (as of this writing) and there's potential for wonky interactions. The cleanest solution I've found is the ipfs-rpi repo created by claudiobizzotto.

Start by cloning the repo and changing into the directory:

```
cd ~/
git clone https://github.com/claudiobizzotto/ipfs-rpi.git
cd ipfs-rpi
```

Now you can use the install script in the directory to install IPFS:

`./install`

After running through the installation, you can check whether IPFS installed correctly with:

`ipfs version`


The entire procedure, plus the one for IPFS-Cluster is here:

_Installing IPFS & IPFS-Cluster on Raspberry Pi: https://aadhi.rocks/installing-ipfs-ipfs-cluster-on-raspberry-pi/_

#### Instaling IPFS-Update
To install run this in bash: `go get -u github.com/ipfs/ipfs-update`

To verify what version of ipfs-update is installed: `ipfs update -v`

To check for available versions of ipfs: `ipfs-update versions`

To install any given version of ipfs: `ipfs-update install [nameoftheversion]`

***

## Setting up SFTP access via SSH
SFTP stands for (SSH File Transfer Protocol, also known as Secure File Transfer Protocol). Basically instead of accessing the files in your Raspberry Pi via FTP, you do it via the FTP protocol inside an SSH shell = faster and safer!

First step is to enable SSH access in your Raspberry Pi:

1. Open the terminal
2. type: `sudo raspi-config`
3. go to **Advanced Options -> SSH**
4. choose **ENABLE**

To connect from your other computer, use an FTP client like Filezilla: https://filezilla-project.org/download.php
and set a new connection, put the local IP address and the Raspberry Pi username and password. Remember that contrary to FTP that uses Port 21, SSH uses Port 22.
Furthermore, if you want to access your Raspberry Pi from outside your LAN, you'll have to set up a Port Forwarding on your router for Port 22.

If you are using Total Commander to connect: you must install this plugin --> http://www.totalcommander.ch/win/fs/sftpplug.zip

As well as clicking on **Network Neighborhood** and **Secure FTP**. Further instructions are there in a text file.
