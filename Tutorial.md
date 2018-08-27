This tutorial shows how the mobile hearing aid prototype with the latest version (currently version 0.9) of the SD-card image can be employed with the Bluetooth remote control.

# Preparation
You will need the [hardware](Home#hardware-list) with the most recent copy of the [SD-card image](Image#Download), and you need to [pair the Bluetooth controller](Bluetooth#pairing-a-bluetooth-device).
Most importantly, you will need a [calibrated setup](Calibration).

# Controller layout
![Image](https://github.com/m-r-s/hearingaid-prototype/blob/0.9/images/controllerlayout.jpg)
The image shows the [controller configuration](https://github.com/m-r-s/hearingaid-prototype/blob/0.9/tools/userinterface.m#L23) with version 0.9 of the SD-card image.

## Default layout
The _default_ game pad layout already provides many functions.

The prototype can be power off by pressing the START (Power OFF) button, which is intuitive for Windows users ;). 

The output of the openMHA can be switched off using the SELECT (Mute MHA) button.
This feature can be used to only hear the direct sound.

The button DPAD DOWN (Amplification OFF) enables the use of the identity plugin.
In this configuration the device has as little effect as possible on sound perception, we could also call this mode "transparent" mode.
If it everything would be perfect, you should not hear a difference to when not using the device.

The button DPAD UP (Amplification ON) enables the use of the multi-band compressor plugin.
In this mode the amplification depends on the selection of the gaintable which can be selected/changed with the A, B, and X button.





# Individualization

# Controller layout with individualization