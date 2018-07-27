The Raspberry Pi 3 sports Bluetooth connectivity which can be used to control the prototype.

Since version 0.7 of the [SD-card image](Image), a script which tries to connect to a connected device (tested with the 8BitDo ZERO) is started on boot.

The [current configuration](https://github.com/m-r-s/hearingaid-prototype/blob/0.7/tools/control/actions.sh) is that the button "A" powers off the device.
All other buttons only result in a message that the corresponding button has been pressed.
