The prototype can also be controlled from a remote PC, e.g. a laptop with touchscreen, in a more interactive way than it is possible with the [openMHA fitting GUI](Fitting#fitting-with-openmhas-graphical-user-interface) or the [bluetooth controller](Bluetooth).

Since version 1.2 (yet unreleased) of the [SD-card image](Image), a [script](https://github.com/m-r-s/hearingaid-prototype/blob/master/netcommand.sh) which queues commands from the network started on boot.
It allows to easily toggle/set actions/variables from a remote PC and design a more interactive self-fitting experience.

An example is implemented in [https://github.com/m-r-s/hearingaid-prototype/blob/master/tools/selffitting_gui.m](https://github.com/m-r-s/hearingaid-prototype/blob/master/tools/selffitting_gui.m)
![Image](https://github.com/m-r-s/hearingaid-prototype/blob/master/images/selffitting.jpg)
