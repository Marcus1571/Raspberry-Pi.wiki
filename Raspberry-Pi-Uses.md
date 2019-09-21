This page lists all the uses I found practical for the Raspberry Pi, they are all intended to be headless and 24/7:

## NordVPN on a Raspberry PI

The list of commands to type in the terminal in succession to connect:
1. `sudo apt-get install openvpn`
2. `cd /etc/openvpn`
3. `sudo wget https://downloads.nordcdn.com/configs/archives/servers/ovpn.zip`
4. `sudo apt-get install ca-certificates`
5. `sudo apt-get install unzip`
6. `sudo unzip ovpn.zip`
7. `sudo rm ovpn.zip`
8. `cd ovpn_tcp` - For TCP or  `cd ovpn_udp` - For UDP
9. `sudo openvpn the.name.of.the.server.suggested.to.you.at.our.server.recommender.udp.ovpn`

`sudo systemctl status openvpn`

`host myip.opendns.com resolver1.opendns.com`

***

## Transmission Torrent Client

`sudo apt-get install transmission`

***

## Pi-hole
https://pi-hole.net/

https://github.com/pi-hole/pi-hole/#one-step-automated-install

`curl -sSL https://install.pi-hole.net | bash`