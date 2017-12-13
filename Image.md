# Download
* [SD-card image (version 0.1-pre)](https://cloudstorage.uni-oldenburg.de/s/eV4pKm9fU3W4Z2u/download?path=%2F&files=raspbian-openMHA-0.1-pre.img.xz)

# Creation
To create the images that are available for download the following steps are performed.:
1. Mount the two partitions of the SD card
2. Add <code> init=/usr/lib/raspi-config/init_resize.sh</code> to the first line of the file 'cmdline.txt' on the boot partition
3. Remove any private or unneeded data from the root partition, e.g. '/home/pi/.bash_history'
4. Unmount the two partitions
5. Run <code>zerofree</code> on the root partition
6. Copy the whole SD card content to an image file with diskdump (dd)
7. Shrink the image to the minimal size, e.g., with the script provided here: https://www.raspberrypi.org/forums/viewtopic.php?f=91&t=58069#p436666
8. compress the image with xz -9

# Signing
I (Marc René Schädler) sign the released images with GPG.
The signatures can be found in the repository:
https://github.com/m-r-s/hearingaid-prototype/tree/master/signatures
