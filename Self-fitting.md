**WIP: This article is work-in-progress**

The prototype can also be controlled from a remote PC, e.g. a laptop with touchscreen, in a more interactive way than it is possible with the [openMHA fitting GUI](Fitting#fitting-with-openmhas-graphical-user-interface) or the [bluetooth controller](Bluetooth).

Since version 1.2 of the [SD-card image](Image), a [script](https://github.com/m-r-s/hearingaid-prototype/blob/master/netcommand.sh) which queues commands from the network [started on boot](https://github.com/m-r-s/hearingaid-prototype/blob/master/start.sh#L77).
It allows to easily toggle/set actions/variables from a remote PC and design a more interactive self-fitting experience.

An [example is implemented in Octave](https://github.com/m-r-s/hearingaid-prototype/blob/master/tools/selffitting_gui.m)
![Image](https://github.com/m-r-s/hearingaid-prototype/blob/master/images/selffitting.jpg)

The example code requires `netcat` and sends the commands to 127.0.0.1 port 33338.
In order to pass the commands to the prototype you need to forward the local port 33338 to the prototype, i.e., connect with `ssh -L33338:localhost:33338 pi@172.24.1.1` under Linux, and run at least version 1.2 of the SD-card image on the prototype.

# Hearing thresholds
The example GUI allows to provide an individual frequency-dependent hearing loss for the left and right ear.
The [toy prescription rule](https://github.com/m-r-s/hearingaid-prototype/blob/master/tools/prescription_minimalistic.m) is then used to [calculate a gain table](https://github.com/m-r-s/hearingaid-prototype/wiki/Tutorial#toy-prescription-rule) depending on the threshold and the and the values of the sliders.
