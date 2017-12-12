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

![Image]()


### Additional information
