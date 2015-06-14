# Overview
The suggested installation method for most users is to use a pre-built image.  Images are based on the official Raspbian images for the Raspberry Pi.

# Steps
## Download
1. Download the HSMM-Pi image:
 1. Amazon S3 URL:
 1. Torrent URL:
1. Verify the image checksum against the list of release checksums

## Writing the Image
1. See the section [Writing an Image to an SD Card](https://www.raspberrypi.org/documentation/installation/installing-images/) in the Raspberry Pi documentation

## Basic Setup
1. Connect an Ethernet cable from the Raspberry Pi to your computer (crossover)
1. Insert SD card in the Raspberry Pi
1. **Do not connect** any peripherals (HDMI cable, USB WiFi adapter, etc.)
1. Apply power to the Raspberry Pi
1. Allow 2 minutes for the Raspberry Pi to finish starting up
1. SSH to the Raspberry Pi with the default IP address and credentials (pi/raspberry): ssh pi@169.254.54.132
1. Run `sudo raspi-config` and select `Expand filesystem`
1. Exit the setup program and reboot
1. Access the HSMM-Pi web interface using the default IP: http://169.254.54.132/
1. Configure the Network settings for the mesh network and the desired mode for the wired Ethernet adapter (LAN/WAN).
1. Save settings and shutdown
1. Remove power
1. Connect the USB WiFi adapter
1. Apply power to the Raspberry Pi
1. Allow 2 minutes for the Raspberry Pi to finish starting up
1. Access the HSMM-Pi web interface at 172.27.2.1 (or whatever internal IP you've assigned it): http://172.27.2.1/