# **NOTE: This is for advanced users only, venturing into unsupported territory**

The official HSMM-Pi images are created on a Raspberry Pi running Raspbian 2015-05-05 with an 8 GB SD card (large enough to accommodate the underlying OS and the image to be manipulated).

1. Copy a clean Raspbian `.img` file to the Raspberry Pi via SFTP
1. Inspect the image to find the starting block:
```
sudo fdisk -lu 2015-05-05-raspbian-wheezy.img
```
1. Associate the starting block of the root filesystem in the disk image with `/dev/loop0`:
```
sudo losetup -o 62914560 /dev/loop0 /root/images/2015-05-05-raspbian-wheezy.img
```
1. Mount the `/dev/loop0` device:
```
sudo mkdir /mnt/rpi
sudo mount /dev/loop0 /mnt/rpi
```
1. Set the nameserver on the image so that name resolution works during the build:
```
LANG=C chroot /mnt/rpi bash -c "sudo echo nameserver 8.8.8.8 > /etc/resolv.conf"
```
1. Run the installation script:
```
LANG=C chroot /mnt/rpi bash -c "cd /home/pi && sudo -u pi git clone https://github.com/urlgrey/hsmm-pi.git && cd hsmm-pi && sudo -u pi sh install.sh"
```