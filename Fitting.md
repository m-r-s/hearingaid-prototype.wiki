Fitting comprises the [calibration](Calibration) of the device, as well as adjusting the amplification settings for a particular hearing loss. 

# Fitting with openMHAs graphical user interface
OpenMHA comes with a graphical configuration tool which can be used to fit the hearing aid to your individual use. Therefore:

1. Clone openMHA to your PC
2. Connect to the prototype forwarding the configuration port: <code>ssh -L33337:localhost:33337 pi@172.24.1.1</code>
3. Using GNU/Octave (or Matlab) enter the subdirectory "mha/tools/mfiles"
4. Edit the file "mhacontrol.m" and comment out lines 55-57 adding "%" to the beginning of those lines (this will prevent mhacontrol from resetting your calibration, only needs to be performed once)
5. Add the java library: <code>javaaddpath 'mhactl_java.jar'</code>
6. Run mhacontrol: <code>mhacontrol</code>
7. Read the openMHA manual for further instructions: https://github.com/HoerTech-gGmbH/openMHA/blob/master/openMHA_gui_manual.pdf


# Measure the input output (IO) function of the current MHA configuration
A simple possibility to measure the level and frequency dependent gain of the current configuration is to feed signals with a defined level and frequency into the MHA and analyses the corresponding output.
This signal can be a frequency sweep that is repeated at different levels.
Tools to generate such a signal, to feed it into MHA and record simultaneously, and to evaluate the recorded signals are provided in this repository: https://github.com/m-r-s/hearingaid-prototype/tree/master/tools

They are intended to be used as follows:
1. Make sure your set up is calibrated. The software on the SD-card image in the latest version provides a good calibration for the reference hardware. 
2. Log-in via SSH and go to the tools directory: `cd ~/hearingaid-prototype/tools`
3. Generate the sweep signals: `./generate_sinesweeps.m`
4. Copy the generated file to /tmp/: `cp sinesweeps_2ch.wav /tmp/`
5. Be sure that JACK and MHA are running. If unsure, open another terminal via SSH and run `cd ~/hearingaid-prototype && ./start.sh` and leave that window open.
6. Apply the desired fitting
7. Open `njconnect`, press "a" to see all audio connections, navigate to the "Audio Connections" panel pressing "tabulator", disconnect everything using "backspace", and close njconnect "q"
8. Run the playback and record script and wait about 50 seconds until it finishes: `./record_MHAIO.sh /tmp/sinesweeps_2ch.wav 50 /tmp/inout.wav`
9. Check the output for errors that indicate that some ports could not be connected an repeat the last step if you see that error
10. Copy the recorded "inout.wav" to your tools directory: `cp /tmp/inout.wav ~/hearingaid-prototype/tools/`
11. Run the evaluation script: `./evaluate_inout.m` (this can take several minutes)
12. Copy the resulting "inout.eps" (e.g., using scp) to you local PC to see the results


Here is an example output for a "first fit" the "camfit_compr" gainrule with 40dB hearing loss at all frequencies on one side and no hearing loss at the other side:
![Image](https://github.com/m-r-s/hearingaid-prototype/blob/master/images/inout.jpg)
You can see the output levels (in dB full-scale; FS) plotted over the input levels in the upper panel, where the color indicates the corresponding frequency band.
The left panel shows an almost linear gain (parallel to the diagonal) in the range from -60 to -20 dB.
The right panel shows a frequency-dependent compressive behavior in that range.
A polynomial is fitted to the data points of each frequency band.
These corresponding functions are evaluated at different levels (here: -80 -60 -40 -20 0) and the data is plotted in the lower panel against the center frequency of that band.
In this representation, the dashed lines indicate the input levels and the continuous lines show the corresponding frequency dependent output levels, where the colors indicates the respective input and output pairs.