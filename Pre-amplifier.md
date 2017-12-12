# Pre-amplifier
The electret microphones require a voltage of 2 to 10 volts, and the signals they output need to be amplified in order cover the dynamic range of the analog-to-digital converter.
Unfortunately, we did not find a sufficiently mobile and affordable consumer product for this purpose.

Corresponding author: Florian Denk (put email here)


## Stereo-preamp for 2-Pin elektrectret condenser microphones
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


### Additional information

### Assembled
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
