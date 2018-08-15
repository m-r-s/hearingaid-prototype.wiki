# Hardware list
![Image](https://github.com/m-r-s/hearingaid-prototype/blob/master/images/hardware.jpg)

1. [Roland CS-10EM Binaural Microphones/Earphones](http://my.roland.com/products/cs-10em/) ~100€ (not produced anymore) 
2. [Semi-custom pre-amplifier design](https://github.com/m-r-s/hearingaid-prototype/wiki/Pre-amplifier) based on [ELV circuit](https://www.elv.de/smd-mikrofonvorverstaerker-komplettbausatz.html) with 36dB amplification ~35€
3. [Audioinjector.net](http://www.audioinjector.net/rpi-hat) (stereo) £17.50(w/o shipping) [~20€](http://shop.audioinjector.net/detail/sound_card/Stereo+Raspberry+pi+sound+card)
4. [Raspberry Pi 3 model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/) ~35€
5. [SanDisk Ultra 32Gb microSDHC UHS-I](https://www.sandisk.com/home/memory-cards/microsd-cards/ultra-microsd) card ~20€
6. [Intenso Powerbank Q10000](http://intenso.de/produkte_en.php?kategorie=32&&produkt=1481791802) ~15€
7. [Bluetooth controller 8BitDo ZERO](http://www.8bitdo.com/zero/) ~10€
8. Belt bag ~15€


Total: approximately 250€ plus shipping


# Warning and disclaimer
First, a few words of warning:

Hearing aids are medical products!
You use these instructions and the software at you own risk.
The described device can produce very high sound levels.
**Exposure to high sound levels can permanently damage your hearing!**
*You* are responsible for the configuration of the device and the protection of your hearing.

Please read about the consequences of noise induced hearing loss before proceeding to the fun part: https://www.nidcd.nih.gov/health/noise-induced-hearing-loss


# Image download
* [Latest SD-card image (version 0.7)](https://cloudstorage.uni-oldenburg.de/s/eV4pKm9fU3W4Z2u/download?path=%2F&files=raspbian-openMHA-0.7.img.xz)

I (Marc René Schädler) sign the released images with GPG.
The signatures can be found in the repository:
https://github.com/m-r-s/hearingaid-prototype/tree/master/signatures

# Quick start
(see also [Detailed Quick Start](https://github.com/m-r-s/hearingaid-prototype/wiki/Detailed-Quick-start))
1. Connect the hardware according to the image
2. Turn fully to the right all knobs of the sound card
3. Download, extract, and copy the image to the SD card
4. **Make sure that you don't wear the headphones!**
5. Boot the hardware
6. Wait a minute (the first boot takes a bit longer)
7. The new default configuration (starting from version 0.3) will measure the feedback path with a loud noise on every boot (cf. [Feedback](feedback))
8. Wait 30 seconds after the noise stopped. 
9. Try carefully if the loudspeakers of the headphones produce sound
10. Carefully plug-in the in-ear headphones
11. Take out the headphones immediately if you feel uncomfortable
12. Experience an altered perception of sound

## Defaults
**The default wifi-password is "openmha-wifi".**

**The default ssh user name is "pi" and the default password is "openmha".**

The [default openMHA configuration](https://github.com/m-r-s/hearingaid-prototype/blob/master/openMHA.cfg) includes:
* Multi-band dynamic compression

The default [calibration](Calibration) assumes a pre-amplification of 36 dB.
The sound card is by default limited to -25 dB full scale (FS) which is roughly 95 dB SPL.
The simple [default openMHA configuration](https://github.com/m-r-s/hearingaid-prototype/blob/master/openMHA.cfg) loads a plugin for double buffering, calibration, dynamic compression, and sound file playback, where the default gain table (amplification scheme) is set to "no amplification".


# Detailed quick start
For more details about how to set up and connect to the device, please refer to the [Detailed-Quick-start](Detailed-Quick-start) page.


# Set everything up from scratch
If you **don't want to use the pre-configured SD-card image** or if you want to know what has been done to create it, please read the [Instructions](Instructions).


# Configuration of the hearing aid
*Welcome to the world of hearing aids!*

We will have to solve (or should recognize) some very typical problems before you can really "use" the device.
This includes the calibration of the microphones and loudspeakers, the processing latency, the limitations due to feedback, and finally the individualization, i.e., "fitting" to a specific hearing profile.

## Calibration
The goal of [calibrating the setup](Calibration) is to achieve an agreement between physical values and internal values of sound pressure level (SPL).
It is mainly required to correctly determine which sound levels can be heard by the prospective user, and which cannot.

## Latency
The signal processing after recording a signal and before playing it back takes some time, called [latency](Latency).
If the latency is too high it results in undesired perceptual artifacts.


## Feedback
[Feedback](Feedback) is the portion of an emitted signal which is recorded by the microphones.
It mainly depends on the acoustical paths from the loudspeaker to the microphone, i.e., on the physical connection between both.
If feedback-times-amplification exceeds 100% for a certain frequency, the amplitude diverges which results in a loud and unpleasant tone.
Hence, feedback limits the maximum amplification.


## Fitting
Hearing impairment is very individual.
This requires [fitting the provided amplification](Fitting) to the individual hearing profile.
Excessive compression makes the distinction of soft and loud sounds difficult and also can affect speech intelligibility.
