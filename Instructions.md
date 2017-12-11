# Basic setup
1. Download Raspbian stretch lite: https://www.raspberrypi.org/downloads/raspbian/
2. Install the Raspbian image on the SD card: https://www.raspberrypi.org/documentation/installation/installing-images/
3. Check all hardware parts and batteries
4. Connect a USB-keyboard and HMDI-compatible display to the raspberry
5. Connect the remaining hardware, but not the powerbank
6. Connect the powerbank
7. Try to log in, default user is "pi" and default password "raspberry" (with German keyboard layout letters "z" and "y" are swapped)

# Advanced setup
1. Complete the basic setup
2. Run <code>sudo raspi-config</code> (with German keyboard layout the "-" (dash) is on the "?"-key)
   1. Configure your keyboard layout (localization options)
   2. Configure your wi-fi country (localization options)
   3. Enable SSH access (interfacing options)
   4. Change the hostname
   5. Toggle console auto-login (boot options, desktop/cli)
   6. "Finish" the configuration and run "sudo reboot"
   7. Try to log in again
3. Deactivate frequency-scaling: Add a new line with <code>force_turbo=1</code> at the end of <code>/boot/config.txt</code>
4. Disable on-board audio: Comment out dtparam=audio=on in <code>/boot/config.txt"</code>
6. Configure wifi with hostapd ([example hostapd.conf](https://github.com/m-r-s/hearingaid-prototype/blob/master/example-configuration/etc/hostapd/hostapd.conf)) to enable wireless remote access via ssh: https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/
5. Resource for further low latency audio suggestions: https://wiki.linuxaudio.org/wiki/raspberrypi?&

# Sound card setup
1. Add a new line with <code>dtoverlay=audioinjector-wm8731-audio</code> at the end of <code>/boot/config.txt</code>
2. Power off: <code>sudo poweroff</code>
3. Connect the sound card
4. Power on
5. Resource for further instructions: http://www.flatmax.org/phpbb/viewtopic.php?f=5&t=3

The default configuration of the sound card is odd.
You will need to configure it using <code>alsamixer</code>.
Once you are happy with your configuration you can use <code>sudo alsactl store</code> to store that configuration.
It will be loaded the next time you boot.
Here is an [example configuration](https://github.com/m-r-s/hearingaid-prototype/blob/master/example-configuration/var/lib/alsa/asound.state).
Place it in /var/lib/alsa and it will be loaded on the next reboot or with  <code>sudo alsactl restore</code>
