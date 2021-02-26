* Clone the node by [`rpi-clone`](https://github.com/billw2/rpi-clone) into a SD card through USB card reader. 

The '-s' flag adds the host name to the clone. In the example below, the bootable SD card will have hostname `rpi8` in files `/etc/hosts` and `/etc/hostname`.

```shell
sudo ~/rpi-clone/rpi-clone sde -s rpi8
# sde is the device name of SD card
```

* Change the static IP address in `/etc/dhcpcd.conf` to 192.168.1.X for rpiX. (For rpi8, the address should be 192.168.1.**8**).

```shell
# mount the SD card
sudo mount /dev/sde2 /mnt

# change IP
sudo nano /mnt/etc/dhcpcd.conf

# unmount
sudo umount /mnt
```

__Note:__ To configure the speakers `/boot/config.txt` file should be changed according to the version of HiFiBerry. More on this [here](https://www.hifiberry.com/docs/software/configuring-linux-3-18-x/).