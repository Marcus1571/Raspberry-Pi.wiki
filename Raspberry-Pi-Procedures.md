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

## Adding an entry to _fstab_ AKA How to ensure your NTFS external drive loads at boot and not right after boot

In case you have not done this, you need to create the folder where the partition will mount. Now keep in mind that usually the mounting happens on the first connection and the folder should take the name of the _label_ of the drive. So if your drive's label is, for example, _DeepStore_ then the mounting path should be (assuming you remained with the user _pi_) `/media/pi/DeepStore`

So if this is the case we shouldn't need to create the folder, but, in any case here is the command (keep in mind that Linux is **always** case sensitive):

`sudo mkdir /media/pi/DeepStore`

In addition, I would make the user the owner and give him the right to read/write:

`sudo chown pi:pi /media/pi/DeepStore`

`sudo chmod +rw /media/pi/DeepStore`

Now the `fstab` entry:

Install `libblkid1` to see device-specific information: `sudo apt install libblkid1`

Enter sudo `blkid` and look for the stick. The output could be:

```
/dev/sda1: PARTLABEL="Microsoft reserved partition" PARTUUID="725e7bf0-99d2-4c9a-b35f-2e32ed4510e9"
/dev/sda2: LABEL="DeepStore" UUID="0C52A4EE52A4DDA8" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="f551f22f-f598-4173-b0d3-e28147164b42"
/dev/mmcblk0: PTUUID="21b8b26b" PTTYPE="dos"
/dev/mmcblk0p1: LABEL_FATBOOT="RECOVERY" LABEL="RECOVERY" UUID="0805-2243" TYPE="vfat" PARTUUID="21b8b26b-01"
/dev/mmcblk0p5: LABEL="SETTINGS" UUID="a075888c-f7e4-496a-b6d3-eb72c46823fc" TYPE="ext4" PARTUUID="21b8b26b-05"
/dev/mmcblk0p6: LABEL_FATBOOT="boot" LABEL="boot" UUID="5215-D642" TYPE="vfat" PARTUUID="21b8b26b-06"
/dev/mmcblk0p7: LABEL="root" UUID="26313856-93f2-4e61-bf66-687347fb2fcd" TYPE="ext4" PARTUUID="21b8b26b-07"
```

Notice that we need to focus on the UUID of the disk, so in the above example it is **0C52A4EE52A4DDA8**

Then we create the `fstab` entry: `sudo nano /etc/fstab` and append the line:

```
UUID=0C52A4EE52A4DDA8     /media/Data   auto    rw,user,auto    0    0

```

(and afterward give an empty new line to avoid warnings).

If now you want to mount the partition type this in the terminal:

`mount /media/pi/DeepStore`

However, because of the entry `auto` it should be mounted automatically on next boot.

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
alias status='echo && cat /proc/version && echo && uptime && echo && sudo systemctl status openvpn && echo && pihole status && echo && sudo systemctl status deluged && echo && ipfs id && echo && vcgencmd measure_temp && echo && vcgencmd get_mem arm && echo && vcgencmd get_mem gpu && echo && hostname -I && echo && dig +short myip.opendns.com @resolver1.opendns.com && echo && free -h && echo && df -h --output=source,fstype,size,used,avail,pcent,target -x tmpfs -x devtmpfs && echo && sudo parted -l && echo && lsusb'
`

### Total Update
`alias upd='sudo apt update && echo && sudo apt upgrade && echo && sudo apt full-upgrade'`
