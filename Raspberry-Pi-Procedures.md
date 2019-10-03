## Temperatures

`sudo apt-get install sysbench`

`sysbench --test=cpu --cpu-max-prime=20000 --num-threads=4 run`

`vcgencmd measure_temp`


Real Time "1sec" CPU Clock Speed: `watch -n1 vcgencmd measure_clock arm `

Real Time "1sec" CPU TEMP: `watch -n1 vcgencmd measure_temp`

***

## IP Address
### External IP
`curl ifconfig.co`

### Local IP
`hostname -I`

### More External IP commands
`dig +short myip.opendns.com @resolver1.opendns.com`

`dig TXT +short o-o.myaddr.l.google.com @ns1.google.com`

`host myip.opendns.com resolver1.opendns.com`

`dig TXT +short o-o.myaddr.l.google.com @ns1.google.com | awk -F'"' '{ print }'`

`myip="$(dig +short myip.opendns.com @resolver1.opendns.com)"`

`echo "My WAN/Public IP address: ${myip}"`

***

## How to share a folder with a Windows computer from a Raspberry Pi

### Raspberry Pi Part

1. Install SAMBA: `sudo apt install samba samba-common-bin`
2. `sudo nano /etc/samba/smb.conf`
3. Below the workgroup line add one for _WINS_:

`workgroup = WORKGROUP`

`wins support = yes`

4. Create the folder using `mkdir`
5. `sudo nano /etc/samba/smb.conf`
6. Scroll to the bottom of the file and add the following block of text:

```
[PiShare]
comment=Raspberry Pi Share
path=/the_folder_you_have_created_and_intend_to_share
browseable=Yes
writeable=Yes
only guest=no
create mask=0777
directory mask=0777
public=no
```

7. Notice how we tell Samba that public access is not allowed via “public=no” – this means that anyone wanting to access the shared folder must login with a valid user.

In this case the valid user is the user called “pi”. To let Samba know that “pi” is a network user run the command:

`sudo smbpasswd -a pi`

0. The procedure is explained here: https://raspberrypihq.com/how-to-share-a-folder-with-a-windows-computer-from-a-raspberry-pi/

### Windows Part

1. launch the command `netplwiz`
2. click on **Add...**
3. on the bottom choose **Sign in without Microsoft Account (not recommended)**
4. click on **Local account**
5. Fill this out:
```
User name: pi
Password: [the one you set up before]
Hint: whatever you want
```

6. Click **Next** and then **Finish**
7. Select the user (pi) from the list and click on **Properties**
8. Go to the tab called **Group Membership** and select **Other**
9. from the drop-down menu choose **Distributed COM Users**

***

## Format a Linux Disk as an EXT4 from the command line

https://kwilson.io/blog/format-a-linux-disk-as-ext4-from-the-command-line/#comment-39641

***

## Alias I like

To add an alias the command is simple: `alias [name-of-the-alias]='[commands-you-want-to-wrap-in-an-alias]'`

However, by doing so you'll lose it after a reboot.
The alternative is to append such alias to the file `~/.bashrc`

This is the basic command: `echo "alias hello='echo hello'" >> ~/.bashrc`

This way they will be loaded at the boot, the only downside is that in case you need to modify it, you'll need to edit the `~/.bashrc` and go to the bottom of it. 

To do so you can easily use: `sudo nano ~/.bashrc`, when you're done, use **CTRL X** and type **Y**.

Another consideration is that, you might as well open `~/.bashrc` and add a new alias at the bottom yourself; just remember that it won't be active until reboot. If you need it right away cos you cannot reboot, after appending it. Also use the command: `alias [name-of-the-alias]='[commands-you-want-to-wrap-in-an-alias]'`

### Global Status

`
alias status='echo && cat /proc/version && echo && uptime && echo && sudo systemctl status openvpn && echo && pihole status && echo && sudo systemctl status deluged && echo && sudo systemctl status deluge-web && echo && ipfs id && echo && vcgencmd measure_temp && echo && vcgencmd get_mem arm && echo && vcgencmd get_mem gpu && echo && hostname -I && echo && dig +short myip.opendns.com @resolver1.opendns.com && echo && free -h && echo && df -h --output=source,fstype,size,used,avail,pcent,target -x tmpfs -x devtmpfs && echo && sudo parted -l && echo && lsusb'
`

### Total Update
`alias upd='sudo apt update && echo && sudo apt upgrade && echo && sudo apt full-upgrade'`
