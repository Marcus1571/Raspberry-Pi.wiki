## Temperatures

`sudo apt-get install sysbench`

`sysbench --test=cpu --cpu-max-prime=20000 --num-threads=4 run`

`vcgencmd measure_temp`


Real Time "1sec" CPU Clock Speed: `watch -n1 vcgencmd measure_clock arm `

Real Time "1sec" CPU TEMP: `watch -n1 vcgencmd measure_temp`

***

## IP Address

`curl ifconfig.co`

`dig +short myip.opendns.com @resolver1.opendns.com`

`dig TXT +short o-o.myaddr.l.google.com @ns1.google.com`

`host myip.opendns.com resolver1.opendns.com`

`dig TXT +short o-o.myaddr.l.google.com @ns1.google.com | awk -F'"' '{ print }'`

`myip="$(dig +short myip.opendns.com @resolver1.opendns.com)"`

`echo "My WAN/Public IP address: ${myip}"`

***

## How to share a folder with a Windows computer from a Raspberry Pi

https://raspberrypihq.com/how-to-share-a-folder-with-a-windows-computer-from-a-raspberry-pi/

NETPLWIZ

***

## Format a Linux Disk as an EXT4 from the command line

https://kwilson.io/blog/format-a-linux-disk-as-ext4-from-the-command-line/#comment-39641

***