The Raspberry Pi 3 sports Bluetooth connectivity which can be used to control the prototype.

Since version 0.7 of the [SD-card image](Image), a script which tries to connect to a connected device (tested with the 8BitDo ZERO) is started on boot.

# Pairing a Bluetooth device
1. Start `bluetoothctl`
2. Enable scanning with `scan on`
3. Power the Bluetooth device and put it into pairing mode
4. Wait until it is detected
5. Pair the device `pair XX:XX:XX:XX:XX:XX` (substituting the Xs by the MAC)
6. Trust the device `trust XX:XX:XX:XX:XX:XX`
7. Connect the device `connect XX:XX:XX:XX:XX:XX`
8. If this does not work power off and remove the paired device `remove XX:XX:XX:XX:XX:XX` and start over
9. Leave the menu `exit`

# Configuration
The [current configuration](https://github.com/m-r-s/hearingaid-prototype/blob/0.7/tools/control/actions.sh) is that the button "A" powers off the device.
All other buttons only result in a message that the corresponding button has been pressed.
