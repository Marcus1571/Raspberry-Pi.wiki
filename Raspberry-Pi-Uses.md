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

## Transmission Torrent Client

`sudo apt install transmission`

***

## Pi-hole
https://pi-hole.net/

https://github.com/pi-hole/pi-hole/#one-step-automated-install

`curl -sSL https://install.pi-hole.net | bash`

Go here for updated lists: https://discourse.pi-hole.net/t/update-the-best-blocking-lists-for-the-pi-hole-alternative-dns-servers-2019/13620

***

## IPFS (InterPlanetary File System)
https://ipfs.io/

What is IPFS: https://docs.ipfs.io/introduction/overview/

How IPFS Works (Overview): https://ipfs.io/#how

How IPFS Works: https://docs.ipfs.io/introduction/how-ipfs-works

Installing IPFS & IPFS-Cluster on Raspberry Pi: https://aadhi.rocks/installing-ipfs-ipfs-cluster-on-raspberry-pi/

***

## ownCloud (WILL BREAK PI-HOLE !!!)
https://owncloud.org/

https://pimylifeup.com/raspberry-pi-owncloud/ [Installation] (UPDATED to Buster)
