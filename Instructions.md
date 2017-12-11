# Hardware (related)

## Basic setup
1. Download Raspbian stretch lite: https://www.raspberrypi.org/downloads/raspbian/
2. Install the Raspbian image on the SD card: https://www.raspberrypi.org/documentation/installation/installing-images/
3. Check all hardware parts and batteries
4. Connect a USB-keyboard and HMDI-compatible display to the raspberry
5. Connect the remaining hardware, but not the powerbank
6. Connect the powerbank
7. Try to log in, default user is "pi" and default password "raspberry" (with German keyboard layout letters "z" and "y" are swapped)

## Advanced setup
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

## Sound card setup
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


# Software
Update the already installed software and reboot afterwards: <code>sudo apt dist-upgrade</code>

Generally it is advisable to install several packages, some of which are required and some are just for comfort: <code>sudo apt install build-essential haveged ssh mosh byobu git tig htop nmon</code>
"build-essential" is needed for building software, "haveged" seems to help saving entropy which is needed to start the encrypted wifi connections, "byobu" is handy to tile and detach console sessions.


## Jack audio server
1. Install jackd: <code>sudo apt install jackd2 libjack-jackd2-dev</code>
2. Add the following line to the end of the file "~/.bashrc": <code>export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/dbus/system_bus_socket</code>
3. Create the file <code>/etc/dbus-1/system-local.conf</code> and copy the content of the provided [example](https://github.com/m-r-s/hearingaid-prototype/blob/master/example-configuration/etc/dbus-1/system-local.conf).
4. Reboot the Raspberry: <code>sudo reboot</code>
5. Look at a list of the sound cards: <code>aplay -l</code>
6. Try to start jackd with the following command, replacing SOUNDCARD with the name of the soundcard (e.g., "audioinjectorpi" for the Audioinjector soundcard):
<code>jackd -dalsa -dhw:SOUNDCARD -p96 -n4 -r48000 -s</code>
7. Stop jackd pressing Ctrl+C


## njconnect
It can be difficult to connect and disconnect jack clients in the terminal. You can use "njconnect" which is a simple ncurses based interface to control jack connections: https://sourceforge.net/projects/njconnect/

1. To compile it, you first will need to install the ncurses librar"buildy headers <code>sudo apt install libncurses5-dev</code>
2. Compile with: <code>make</code>
3. Run with: <code>./njconnect</code>
4. Press "a" to see the available and established connections and use "tab" to switch between panels
"build


## openMHA
1. Clone the [openMHA](http://www.openmha.org) source code with git: <code>git clone https://github.com/HoerTech-gGmbH/openMHA.git</code>
2. Follow the installation instructions in the README.md file
3. Use the [example configuration](https://github.com/m-r-s/hearingaid-prototype/blob/master/openMHA.cfg) which works with the proposed setup using the Audioinjector soundcard
4. There is also a simple [script to start openMHA](https://github.com/m-r-s/hearingaid-prototype/blob/master/start.sh) which starts jack and openMHA, opening the configuration on port 33337.


## Remote access via SSH
1. Start <code>sudo raspi-config</code>
   1. Change the default password
   2. Enable SSH access (interfacing options)
2. Connect the Raspberry Pi to a local area network
3. Check if it got an IP address: <code>ifconfig</code>
4. Try to connect to that IP address (or the hostname) from a remote PC with ssh
5. Use the -L option of SSH to enable port-forwarding of the MHA-control port: <code> ssh -L33337:localhost:33337 pi@HOSTNAME</code>


## Autostart
To run openMHA automatically when booting the Raspberry Pi: Add the [autostart example](https://github.com/m-r-s/hearingaid-prototype/blob/master/example-configuration/home/pi/add_to_.bashrc) to the end of "~/.bashrc"


# Tests and configuration

## Measuring latency
There are several different ways to measure the processing latency. Here is one example:

1. Configure your soundcard correctly, e.g., adjust the volume with <code>alsamixer</code>
2. Start byobu: <code>byobu</code> (Instead, you can also use different terminals with Ctrl+Alt+F2, Ctrl+Alt+F3, ...)
   1. With byobu, split the window in three tiles, e.g, pressing Shift+F2 twice.
   2. Toggle between the windows with Shift+F3 and Shift+F4
3. Start Jack in one terminal: <code>jackd -dalsa -dhw:audioinjectorpi -p48 -n2 -r48000 -s</code>
4. Start jack_iodelay in another terminal: <code>jack_iodelay</code>
5. Start njconnect in the last terminal and press "a"
6. Connect "jack_delay:out" with "system:playback_1" and "system:capture_1" with "jack_delay:in"
7. Read out the delay: In my example 3.587 ms


## Graphical user interface
OpenMHA comes with a graphical configuration tool which can be used to fit the hearing aid to your individual use. Therefore:

1. Clone openMHA to your PC.
2. Connect to the prototype forwarding the configuration port: <code>ssh -L33337:localhost:33337 pi@HOSTNAME</code>
3. Using GNU/Octave (or Matlab) enter the subdirectory "mha/tools/mfiles"
4. Edit the file "mhacontrol.m" and comment out lines 55-57 adding "%" to the beginning of those lines (this will prevent mhacontrol from resetting you calibration, only needs to be performed once)
5. Add the java library: <code>javaaddpath 'mhactl_java.jar'</code>
6. Run mhacontrol: <code>mhacontrol</code>
7. Read the openMHA manual for instructions: https://github.com/HoerTech-gGmbH/openMHA/blob/master/openMHA_gui_manual.pdf


## Calibration
The goal of calibrating the setup is to achieve an agreement between physical values and internal values of sound pressure level (SPL).
In other words, if the current sound pressure is, e.g., 70 dB SPL, the internal measure of the sound pressure should be 70 dB SPL as well; and for the output vice versa.

In openMHA this is achieved by setting the values of <code>mha.calib_in.peaklevel</code> and <code>mha.calib_out.peaklevel</code>.
You can read out the current internal levels with the Octave-based openMHA GUI using the "levels" tool.
There, it can help to select the 2 second averaging.

### Ad-hoc "calibration" without level meter
Configure the hearing aid prototype with the "nogain" fitting (using the openMHA GUI).

Ask someone to talk normally and continously in a quiet environment and read out the internal levels at a distance of 1 meter. 
To "calibrate" the input, configure <code>mha.calib_in.peaklevel</code> such that the internal value is about 65 dB in that situation.

Then, find a noisy environment with a constant level, e.g., switch on a hair dryer, microwave oven, or vacuum cleaner.
To calibrate the output, configure <code>mha.calib_in.peaklevel</code> such that the perceived loudness is similar when hearing with the hearing aid prototype and without it.

