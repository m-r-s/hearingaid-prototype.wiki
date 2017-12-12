The electret microphones require a voltage of 2 to 10 volts, and the signals they output need to be amplified in order cover the dynamic range of the analog-to-digital converter.
Unfortunately, we did not find a sufficiently mobile and affordable consumer product for this purpose.

Corresponding author: Florian Denk (put email here)


# Stereo-preamp for 2-Pin elektrectret condenser microphones
The device is optimized for the Roland CS-10EM Binaural Microphones/Earphones.
Amplifiers are modified from [complete set available at ELV](http://www.elv.de/smd-mikrofonvorverstaerker-komplettbausatz.html)
The delivered IC should be replaced by a Texas Instruments OPA 2134, which hast the same layout.
It provides far superior noise levels and THD.
The gain of the 2-stage amplifier can be adjusted by the resistor R11.

The gain is computed by G = (1+R6/R5) * R11/R10 = 11 * R11/1kΩ

| Gain          | 20 dB | 25 dB | 30 dB | 35 dB | 40 dB |
| ------------- | ----- | ----- | ----- | ----- | ----- |
| R11 / kΩ      | 0.901 | 1.617 | 2.875 | 5.112 | 9.091 |

![Pre-amplifier circuit](https://raw.githubusercontent.com/m-r-s/hearingaid-prototype/master/images/pre-amplifier-circuit.png)


## Additional information
* The amplifier inverts the signal!
* The supply voltage is delivered to the microphone. Make sure the particular electret microphone is compatible with the supply voltage of the amplifier.
* The maximum output voltage amplitude of the amplifier is a bit less than half the supply voltage – keep this in mind when setting the gain
* Voltage supply (between ST2 and ST 3)
  * 1x 9V Block battery. Capacity is 500-700 mAh, should last about 20 h
* It is handy to use an operation LED parallel to the voltage supply
* A one-channel switch of the positive voltage terminal of the battery is sufficient
* For a stereo amplifier, two amplifiers can be placed in one housing
   * Recommended: https://www.reichelt.de/Kunststoff-Kleingehaeuse/GEH-KSB-01B/3/index.html?ACTION=3&LA=2&ARTICLE=73220&GROUPID=7715&artnr=GEH+KSB+01B&SEARCH=%252A


* External Connections:
   * Input: 1x 3.5 mm stereo jack (connection to microphones). Tip: Microphone 1 signal, Ring: Microphone 2 signal, Sleeve: Ground
   * Output: 50 cm stereo Cinch cable male (to soundcard). Make sure there is a cable relief!
   * Put both to short side of the housing
* Internal connections:
   * Battery: ST1 / ST2, both amplifiers in parallel
   * Connection to microphones: Tip: Microphone 1 signal (-> ST4, Amp 1), Ring: Channel 2 (-> ST4, Amp 2), Sleeve: Masse (-> ST5 Amp 1 + Amp 2), 
   * Connection to Soundcard: white cinch cable: Signal to ST7, Ground to ST7 (both Amp 1). red cinch cable: Signal to ST7, Ground to ST7 (both Amp 2)


## Assembled
![Pre-amplifier assembled](https://raw.githubusercontent.com/m-r-s/hearingaid-prototype/master/images/pre-amplifier-open.png)

| Components per Box | Units required | Unit price | Price |
| --- | --- | --- | --- |
| [Microphone amplifier set incl. PCB](http://www.elv.de/smd-mikrofonvorverstaerker-komplettbausatz.html) | 2 | 6 € | 12 € |
| Additional SMD resistor, cables, solder | 2 | 0.5 € | 1 € |
| [Texas Instruments OPA 2134 Operational Amplifier](https://www.reichelt.de/ICs-NE-STV-/OPA-2134-UA/3/index.html?ACTION=3&GROUPID=2915&ARTICLE=26823) (Make sure the layout is compatible with the PCB) | 2 | 3 € | 6 € |
| Jack socket, cinch cable | 1 | 5 € | 5 € |
| Housing | 1 | 2 € | 2 € |
| --- | --- | --- | --- |
| Total | | | **26 €** |
