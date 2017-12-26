Fitting comprises the [calibration](/Calibration.md) of the device, as well as adjusting the amplification settings for a particular hearing loss. 

# Fitting with openMHAs graphical user interface
OpenMHA comes with a graphical configuration tool which can be used to fit the hearing aid to your individual use. Therefore:

1. Clone openMHA to your PC
2. Connect to the prototype forwarding the configuration port: <code>ssh -L33337:localhost:33337 pi@HOSTNAME</code>
3. Using GNU/Octave (or Matlab) enter the subdirectory "mha/tools/mfiles"
4. Edit the file "mhacontrol.m" and comment out lines 55-57 adding "%" to the beginning of those lines (this will prevent mhacontrol from resetting you calibration, only needs to be performed once)
5. Add the java library: <code>javaaddpath 'mhactl_java.jar'</code>
6. Run mhacontrol: <code>mhacontrol</code>
7. Read the openMHA manual for further instructions: https://github.com/HoerTech-gGmbH/openMHA/blob/master/openMHA_gui_manual.pdf